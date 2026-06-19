# RTB 엔진 최종 아키텍처

> 현재 운영 중인 RTB Decision 엔진의 파이프라인 구조를 설명한다. ML 모델 선정 과정(Word2Vec vs BERT)과 단일→태그별 임베딩 전환 배경은 [ADR: ML 모델 선정](#)을 참고.

---

## 1. 한눈에 보기

RTB 엔진은 광고 요청(블로그 글 맥락 + 방문자 행동)을 받아 가장 적합한 캠페인 하나를 선정한다. 처음부터 단계를 추상 인터페이스로 분리해, 알고리즘이 바뀌어도 구현체만 교체하면 되도록 설계했다.

```mermaid
flowchart LR
    REQ[광고 요청\nblogKey, postUrl,\nisHighIntent] --> M[Matcher\nML 유사도 후보 필터]
    M --> H[고의도 분리\nisHighIntent]
    H --> S[Scorer\nCPC + 유사도 가중평균]
    S --> SEL[Selector\n우승자 선정]
    SEL --> STORE[AuctionStore\n+ BidLog 기록]
    STORE --> RES[winner 캠페인 반환]
```

각 단계(`Matcher` / `Scorer` / `Selector`)는 추상 인터페이스이며, 현재는 Transformer 기반 구현체가 주입돼 있다(`rtb.module.ts`의 provider).

---

## 2. 파이프라인 5단계

| 단계 | 역할 | 현재 구현 |
|---|---|---|
| 1. Matcher | 후보 필터링 | 태그별 임베딩 코사인 유사도 ≥ 임계값 |
| 2. 고의도 분리 | 캠페인 분리 | SDK의 `isHighIntent` 플래그로 1차/2차 광고 분리 |
| 3. Scorer | 점수 계산 | `CPC × 0.3 + 유사도 × 100 × 0.7` |
| 4. Selector | 우승자 선정 | 최고 점수 캠페인, 동점 시 가격 기준 |
| 5. Storage | 경매 기록 | AuctionStore + BidLog (승패 무관 전건 기록) |

---

## 3. 매칭 — 태그별 임베딩

캠페인의 각 태그를 미리 임베딩해 Redis에 저장해두고(`embeddingTags`), 비딩 시점에는 ML 호출 없이 Redis에서 꺼내 요청 맥락과 코사인 유사도를 계산한다.

```mermaid
flowchart LR
    REQ[광고 요청<br/>postUrl·태그·isHighIntent] --> EMB[요청 임베딩 1회 생성]
    EMB --> SIM[캠페인별 태그 임베딩과<br/>코사인 유사도]
    SIM --> M[Matcher<br/>임계값 이상 후보]
    M --> SC[Scorer<br/>CPC×0.3 + 유사도×0.7]
    SC --> SEL[Selector<br/>최고 점수 선정]
    SEL --> WIN[winner 캠페인]
```

정규화된 벡터를 쓰므로 코사인 유사도를 내적만으로 계산한다. 모델 미준비 등 캐시 미스 시에는 fallback으로 ML을 직접 호출하고 로그를 남긴다.

> 점수식의 가중치(0.3 / 0.7)와 모델 선택 근거는 [ADR: ML 모델 선정](#) 참고.

---

## 4. 가용성 우선 설계

후보가 0개이거나 모델이 아직 준비되지 않은 상황에서, 빈 응답 대신 동작을 이어가는 쪽을 택했다.

- 모델 미준비 시 Matcher는 빈 배열 반환 → RTB 전체 중단 대신 후보 0개로 진행
- 후보가 없을 때 사전 등록된 Fallback 캠페인 반환 (가용성 우선의 의도적 결정)

---

## 5. ML 엔진 통합 방식

외부 ML 서버(Python 사이드카) 없이 NestJS 프로세스 안에서 ONNX 런타임으로 모델을 실행한다. 인프라 단순화와 비딩 latency 확보가 목적이다. 추상 `MLEngine` 인터페이스 뒤에 두어, 향후 다국어 모델 등으로 교체할 여지를 남겼다.

---

## 6. 사용 기술

`@xenova/transformers`(Transformer.js, ONNX 런타임) · Xenova/all-MiniLM-L6-v2(384차원) · 코사인 유사도(정규화 내적) · NestJS 추상 인터페이스(Strategy) + DI provider 교체 · `Promise.all` 병렬 유사도 계산

---

## 관련 문서

- [ADR: ML 모델 선정 (Word2Vec vs BERT)](#) — 모델 비교, 임베딩 구조 전환, 점수식 가중치
- [Xenova‐all‐MiniLM‐L6‐v2 가이드](#) — 모델 사용법
- [Redis 캐싱 전략 최종 아키텍처](#) — embeddingTags가 저장되는 곳
- [RTB 비딩 지출 흐름 최종 아키텍처](#) — 선정 이후 예산 처리