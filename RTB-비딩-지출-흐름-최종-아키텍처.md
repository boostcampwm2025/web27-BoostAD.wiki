# RTB 비딩 지출 흐름 최종 아키텍처

> 현재 운영 중인 예산 차감·롤백 흐름을 설명한다. "왜 클릭 후 차감이 아니라 선제적 차감인가" 등 결정 배경과 1원 경계값·정합성 버그 추적기는 [ADR: 비딩 지출 흐름 — 선제적 차감 결정](#)을 참고.

---

## 1. 한눈에 보기

CPC 과금 모델이라 **클릭이 있어야 실제 과금**이 확정된다. 하지만 같은 캠페인이 여러 비딩에 동시 참여하면 예산을 초과할 수 있어, 비딩 참여 시점에 **선제적으로 예산을 Hold**하고 결과에 따라 유지(Deduct)하거나 되돌린다(Rollback).

```
비딩 참여 → Hold (선제 증가)
  ├─ 비딩 패배       → Rollback (즉시)
  └─ 비딩 승리 → 노출 → 클릭 발생   → Deduct 확정 (과금)
                        └ 클릭 없이 이탈 → Rollback (Beacon 또는 TTL)
```

핵심은 **Lua atomic 연산**으로 검증과 증가를 한 번에 묶고, **롤백 경로를 이중화**해 클라이언트가 어떻게 사라져도 예산이 누락되지 않게 하는 것이다.

---

## 2. 예산 증감 — Lua atomic

검증과 증가 사이의 race condition을 막기 위해 Lua Script로 단일 원자 연산으로 처리한다. 반환 코드를 정교하게 설계해 어떤 이유로 실패했는지 외부에서 추적 가능하다.

```
INCREMENT 반환 코드:
   1  = 성공
   0  = 일일 예산 초과
  -1  = 총 예산 초과
 -99  = 캐시 미스 (캠페인 없음)
```

DECREMENT는 대칭으로 음수 방지 가드를 포함한다. (경계값은 `>` 로 처리 — `dailySpent + cpc == dailyBudget`이면 통과. 자세한 배경은 ADR 참고.)

---

## 3. 전체 시퀀스

### 플로우 차트

```mermaid
flowchart LR
    A[비딩 요청] --> B{예산 검증}
    B -->|초과| C[참여 불가]
    B -->|통과| D[선제 증가<br/>Redis += cpc]
    D --> E{비딩 결과}
    E -->|패배| F[롤백<br/>Redis -= cpc]
    E -->|승리| G[노출 + ViewLog]
    G --> H{사용자 행동}
    H -->|클릭| I[과금 확정<br/>DB Write-Through]
    H -->|이탈/TTL 만료| J[롤백<br/>Redis -= cpc]
    I -.->|자정 Cron| K[(DB 정산<br/>ClickLog 기준)]
```

### 시퀀스

```mermaid
sequenceDiagram
    participant SDK
    participant RTB
    participant Lua as Lua Script
    participant Redis
    participant DB

    Note over SDK,DB: 비딩 → 노출 → 클릭 (정상 경로)
    SDK->>RTB: POST /sdk/decision
    RTB->>Lua: incrementSpent (검증+증가)
    Lua-->>RTB: 1 (성공)
    RTB->>RTB: Scorer + Selector
    RTB->>Lua: decrementSpent (패배 캠페인 롤백)
    RTB-->>SDK: {auctionId, campaign}

    SDK->>RTB: POST /sdk/campaign-view
    RTB->>Redis: rollbackInfo (15분 TTL)
    RTB->>Redis: rollbackBackup (30분 TTL, Failsafe)

    SDK->>RTB: POST /sdk/campaign-click
    RTB->>Redis: rollbackInfo/Backup 존재 검증
    Note right of RTB: 둘 다 없으면 클릭 무효
    RTB->>DB: incrementSpent (실시간 동기화)
    RTB->>Redis: rollbackInfo + Backup 삭제

    Note over SDK,DB: 페이지 이탈 (Beacon)
    SDK->>RTB: POST /sdk/campaign-dismiss (HTTP 204)
    RTB->>Lua: decrementSpent
    RTB->>Redis: rollbackInfo + Backup 삭제

    Note over SDK,DB: 브라우저 강제 종료 (Failsafe)
    Redis-->>Redis: __keyevent@0__:expired
    Note right of Redis: TTL Worker가 backup 키 조회 → decrementSpent
```

---

## 4. 롤백 경로 — 삼중 안전망

클라이언트는 어떤 식으로든 사라질 수 있다고 가정하고 세 경로를 둔다.

| 시나리오 | 트리거 | 롤백 주체 |
|---|---|---|
| 비딩 패배 | 경매 종료 | RTB가 즉시 decrement |
| 페이지 이탈 / 탭 닫기 | `beforeunload` / `visibilitychange` | SDK Beacon → Dismiss |
| 브라우저 강제 종료 / 네트워크 단절 | TTL 만료 | TTL Worker (backup 키) |

**이중 키 패턴**: `rollbackInfo`(15분, 정상 경로용)와 `rollbackBackup`(30분, Failsafe용)을 함께 둔다. 정상 경로(클릭/Dismiss)에서는 두 키를 모두 삭제하고, Beacon이 도달하지 못하면 backup 키의 TTL 만료를 Keyspace Notification으로 감지해 Worker가 롤백한다.

> **롤백 키 = 권한 토큰**: 키의 존재 자체가 "이 view는 아직 과금 가능하다"는 신호다. 클릭 시점에 두 키가 모두 없으면 이미 롤백된 view로 간주하고 클릭을 무효화한다. (Dismiss 후 복귀 클릭으로 인한 정합성 오류 방지 — ADR 참고.)

---

## 5. DB 동기화 — 실시간 + Cron 이중

Redis가 1차 저장소지만 Source of Truth는 MySQL이다. 두 경로를 함께 운영한다.

- **클릭 시점 실시간**: ClickLog 저장 직후 DB `incrementSpent` (fire-and-forget로 응답 latency 보호)
- **자정 Cron 정산**: ClickLog 기반 재집계로 하루치 정합성 확정 ([ADR: Redis↔DB 정합성 전략](#) 참고)

---

## 6. 사용 기술

Redis(`JSON.NUMINCRBY`, Lua Script, Keyspace Notifications `Ex`) · BullMQ TTL Worker · SDK `navigator.sendBeacon` + `beforeunload`/`visibilitychange` · NestJS `@Cron` · TypeORM pessimistic write lock(예산 환불)

---

## 관련 문서

- [ADR: 비딩 지출 흐름 — 선제적 차감 결정](#) — 클릭 후 차감과의 trade-off, 1원 경계값, 정합성 버그 추적
- [ADR: Redis↔DB 정합성 전략](#) — Cron 정산과 보정
- [어뷰징 방지 적용](#) — viewId 검증과 중복 클릭 차단 (이 문서의 롤백 키 검증과 연결)
- [Redis 캐싱 전략 최종 아키텍처](#) — dailySpent/totalSpent가 저장되는 곳