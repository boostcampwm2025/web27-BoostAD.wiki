# Redis 캐싱 전략 최종 아키텍처

> 현재 운영 중인 캐싱 구조를 설명한다. v1→v4에 이르는 결정 과정과 폐기된 시도(RediSearch 등)는 [ADR: Redis 캐싱 아키텍처 진화](#)를 참고.

---

## 1. 한눈에 보기

RTB 비딩은 응답 시간이 짧아야 하므로, 캠페인·블로그 데이터를 Redis(RedisJSON)에 캐싱하고 MySQL을 Source of Truth로 둔다. 비딩 hot path는 Redis만 읽고, 영속성과 정산은 MySQL이 책임진다.

```mermaid
graph LR
    subgraph API["API 프로세스"]
        RTB[RTB Decision]
        CAMP[CampaignService]
    end
    subgraph Worker["Worker 프로세스"]
        EMB[임베딩 생성]
    end
    subgraph Redis["Redis (RedisJSON)"]
        CK[campaign:id JSON]
        BK[blog:exists:set]
    end
    MySQL[(MySQL\nSource of Truth)]
    Queue[[BullMQ\nembedding-queue]]

    RTB -->|읽기 only| CK
    CAMP -->|CUD| CK
    CAMP -->|CUD| MySQL
    CAMP -->|임베딩 작업| Queue
    Queue --> EMB
    EMB -->|embeddingTags 저장| CK
```

---

## 2. 데이터 구조

캠페인은 RedisJSON 단일 문서로 저장한다. 핵심은 **태그별 임베딩**(`embeddingTags`)을 미리 계산해 넣어두는 것이다. 비딩 시점에 ML 모델을 호출하지 않고 Redis에서 바로 꺼내 코사인 유사도를 계산한다.

```typescript
// campaign:{id}
{
  id, advertiserId, status,        // PAUSED/ACTIVE 등
  cpc, totalBudget, dailyBudget,
  dailySpent, totalSpent,          // RTB가 실시간으로 수정하는 필드
  tags: ["React", "TypeScript"],
  embeddingTags: {                 // 사전 계산된 태그별 384차원 벡터
    React: [0.1, 0.2, ...],
    TypeScript: [0.3, 0.1, ...]
  }
}
```

블로그는 존재 검증만 필요하므로 `blog:exists:set` 형태로 가볍게 둔다. (블로그 임베딩은 매칭에서 쓰지 않아 캐싱하지 않는다.)

---

## 3. 초기화 — 이벤트 기반

ML 모델 로딩이 끝나야 임베딩을 만들 수 있으므로, 모듈 초기화 순서에 의존하지 않고 이벤트로 묶는다.

```
XenovaMLEngine.onApplicationBootstrap()
  → 모델 로딩 완료 → emit('ml.model.ready')

@OnEvent('ml.model.ready')
  → CampaignService: 전체 캠페인 Redis 로딩 + BullMQ 임베딩 큐
  → BlogService: blog:exists:set 로딩
```

부팅은 2단계다. 핵심 인덱스만 즉시 로딩해 서버를 띄우고(Phase 1), 전체 캐싱·임베딩은 백그라운드로 채운다(Phase 2). 캐시 미스 시 DB 폴백이 있어 부팅 중에도 서비스된다.

---

## 4. CUD 동기화 전략

작업마다 우선순위가 달라 전략을 다르게 둔다.

| 작업 | 순서 | 우선순위 |
|---|---|---|
| **Create** | DB First → Redis | 크레딧 차감 트랜잭션 무결성 |
| **Update** | Redis PAUSED 즉시 → DB → Redis 동기화 | 수정 중 비딩 차단 |
| **Delete** | Redis First → DB soft delete → 예산 환불 | 삭제된 캠페인의 비딩 즉시 차단 |

Update에서 `dailySpent`/`totalSpent`는 RTB가 실시간으로 건드리는 필드라 **덮어쓰지 않고** 나머지 필드만 부분 업데이트한다(`JSON.SET $.field`). 태그가 실제로 바뀐 경우에만 임베딩을 재생성한다(`areTagsEqual` Set 비교).

---

## 5. hot path 보호

`getAllCampaigns()`는 비딩마다 호출되는 경로라 세 가지로 보호한다.

- **TTL 인메모리 캐시(10초)**: 같은 결과를 짧게 재사용
- **In-flight dedup**: 동시에 들어온 동일 요청을 단일 Promise로 묶음
- **Pipeline batch(200)**: 다건 JSON.GET을 묶어 라운드트립 감소

상세 배경은 [ADR: Redis 캐싱 아키텍처 진화](#)의 heap spike 항목 참고.

---

## 6. 사용 기술

Redis Stack(RedisJSON) · ioredis · BullMQ(jobId 중복 방지) · NestJS `@OnEvent`, `OnApplicationBootstrap` · MySQL/TypeORM(Source of Truth)

---

## 관련 문서

- [ADR: Redis 캐싱 아키텍처 진화 (v1→v4)]() — 왜 이 구조가 됐는지, 폐기된 시도 포함
- [ADR: Redis↔DB 정합성 전략](#) — 정산·보정 흐름
- [RTB 비딩 지출 흐름 최종 아키텍처](#) — dailySpent/totalSpent를 쓰는 쪽