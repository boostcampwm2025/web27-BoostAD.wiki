# ADR: Redis↔DB 정합성 전략

> 이 문서는 **Redis(1차 저장소)와 MySQL(Source of Truth) 사이의 정합성을 어떻게 유지·검증·보정하는지**를 기록한다. 비딩 시점의 실시간 차감 흐름은 [ADR: 비딩 지출 흐름](#)을, 캐싱 동기화 구조는 [ADR: Redis 캐싱 진화](#)를 참고.

---

## 1. 목적과 배경

RTB hot path(비딩·노출·클릭)는 Redis를 우선 읽고 쓴다. 그래야 latency를 지킬 수 있다. 하지만 예산·지출 같은 금전 데이터는 결국 MySQL이 진실이어야 한다. 문제는 **두 저장소가 어긋날 수 있다**는 점이다.

어긋남은 두 종류다.
- **실시간 경로의 누락** — Beacon 미도착, 강제 종료 등으로 롤백이 빠지는 경우
- **누적 드리프트** — 실시간 동기화가 다 돼도 미세한 차이가 시간이 지나며 쌓이는 경우

이 둘을 각각 다른 장치로 막는다.

---

## 2. 목표

- Redis 망실이 **데이터 손실이 아니라 latency 저하로만** 끝나게 한다
- 실시간으로 정합성을 **유지**하고, 주기적으로 **검증·보정**한다
- 정산 작업이 서로 겹쳐 또 다른 불일치를 만들지 않게 한다

---

## 3. 핵심 설계 원칙

1. **Redis = hot data, MySQL = Source of Truth** — 역할을 명확히 분리
2. **ClickLog가 진실의 근거** — 과금은 결국 클릭 기록에서 재구성 가능해야 함
3. **이중 동기화** — 실시간(유지) + Cron(검증·보정)
4. **한 시점에 한 작업** — 정산 단계들이 시간대로 겹치지 않게 분리

---

## 4. 구성 요소

### 4.1 실시간 동기화 (유지) — #290, #286

클릭이 확정되면 ClickLog 저장 직후 DB `incrementSpent`를 호출한다. 클릭 응답 latency를 보호하려고 `await` 없이 fire-and-forget으로 처리한다. 평상시 Redis와 DB는 이 경로로 맞춰진다.

### 4.2 자정 5단계 Cron (검증·보정)

하루치를 ClickLog 기준으로 재집계해 정합성을 확정한다. 순서가 중요하다 — "한 시점에 한 작업" 원칙으로 단계를 나눈다.

```
1. 종료일 지난 캠페인 → ENDED   (Redis First — 비딩 즉시 차단)
2. 예산 소진 캠페인 → PAUSED    (Redis → DB)
3. ClickLog 기반 Spent 정산     (어제 데이터, ClickLog가 진실)
4. 일일 예산 리셋               (DB → Redis, dailySpent = 0)
5. 시작일 된 캠페인 → ACTIVE    (DB First — PENDING은 Redis에 없을 수 있음)
6. 고아 이미지 정리 (프로덕션만)
```

### 4.3 매시 정합성 보정 Cron

자정까지 기다리지 않고, 매시 정각에 그날 ClickLog를 재집계해 차이를 보정한다. 미세 차이(1~2 클릭)는 무시하고, 임계(예: 100원 초과 차이)만 보정해 불필요한 쓰기를 줄인다.

### 4.4 Batch Lock/Unlock

정산 중인 캠페인은 `ACTIVE → PAUSED`로 잠시 잠가 비딩을 일시 차단하고, 정산 후 복원한다. 배치 단위로 끊고 배치 간 짧은 지연을 둬 부하를 분산한다. 정산 도중의 비딩이 정산 결과를 다시 흔드는 것을 막는 장치다.

---

## 5. 데이터 흐름 — 정상과 보정

```mermaid
flowchart TD
    Click[클릭 확정] --> RT[실시간: DB incrementSpent]
    RT --> Keep[평상시 Redis ≈ DB 유지]

    Hour[매시 정각] --> HourCron[매시 ClickLog 재집계 동기화]
    HourCron --> Diff{임계 초과 차이?}
    Diff -->|예| Fix[보정]
    Diff -->|아니오| Skip[무시]

    Midnight[자정] --> DailyCron[자정 5단계 동기화]
    DailyCron --> Confirm[하루치 정합성 확정 + 예산 리셋]
```

### 매시 동기화 전략

```mermaid
flowchart TD
    Cron[매시 정각 Cron] --> Agg[그날 ClickLog 재집계]
    Agg --> Cmp{Redis vs 재집계<br/>차이 비교}
    Cmp -->|미세 차이<br/>1~2 클릭| Skip[무시]
    Cmp -->|임계 초과<br/>100원 초과| Fix[Redis/DB 보정]
```

### 자정 5단계 동기화 전략

```mermaid
flowchart TD
    Cron[자정 Cron] --> Lock[정산 대상 캠페인<br/>ACTIVE → PAUSED 잠금]
    Lock --> S1[1 · 종료 캠페인 → ENDED]
    S1 --> S2[2 · 예산 소진 → PAUSED]
    S2 --> S3[3 · ClickLog 기반 정산]
    S3 --> S4[4 · 일일 예산 리셋]
    S4 --> S5[5 · 시작일 도래 → ACTIVE]
    S5 --> Unlock[정산 후 상태 복원]
```

---

## 6. 시간대 분리 — 왜 중요한가

캐싱 보정([ADR: Redis 캐싱 진화](#))과 지출 정산이 같은 시점에 돌면, 한 작업이 막 바꾼 값을 다른 작업이 다시 덮어쓰며 새 불일치를 만들 수 있다. 그래서 작업마다 실행 시간대를 명시적으로 분리했다. "정합성을 맞추는 작업이 또 다른 불일치를 만들지 않게" 하는 게 핵심이다.

---

## 7. 망실 복구 관점

Redis가 어떤 이유로 비더라도, ClickLog(MySQL)가 남아 있으면 지출을 재구성할 수 있다. 즉 Redis 망실은 "재집계가 한 번 더 도는" latency 비용이지, 데이터 손실이 아니다. ClickLog 자체는 트랜잭션 commit 이후 InnoDB redo log/binlog로 영속성이 보장된다.

---

## 8. 대안 / 향후 과제

- **DB UNIQUE 제약**(ClickLog viewId 단위)으로 캐시 장애 시에도 중복 적재를 DB에서 차단 (어뷰징 ADR과 연계)
- **binlog 기반 복구 자동화** — 현재는 수동. 운영화 시 daily snapshot + binlog replay
- 보정 임계값(현재 휴리스틱)을 운영 데이터로 튜닝

---

## 관련 문서

- [ADR: 비딩 지출 흐름 — 선제적 차감 결정](#) — 실시간 차감/롤백 경로
- [ADR: Redis 캐싱 진화](#) — 캐싱 동기화·시간대 분리의 다른 축
- [RTB 비딩 지출 흐름 최종 아키텍처](#) — 현재 흐름 요약
- [어뷰징 방지 적용](#) — ClickLog 무결성 보강