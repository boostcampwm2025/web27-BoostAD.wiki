## 📋 문서 개요

**목적**: BoostAD 프로젝트의 RTB 실시간 입찰 시스템에서 돈(dailySpent/totalSpent)의 흐름 설계  

**작성일**: 2026-01-31  

**버전**: v3.0 (설계 문서)  


**핵심 고민 포인트**:

- ✅ **선제적 Spent 증가** - 비딩 참여 시 방어적 예산 검증

- ✅ **롤백 시나리오** - 비딩 패배/클릭 없음 시 Spent 복원

- ✅ **DB 동기화** - Source of Truth(MySQL)와의 정합성 유지

- ✅ **동시성 안전성** - 하나의 캠페인이 여러 비딩에 동시 참여 시 처리

---

## 1. 현재 시스템 구조 분석

### 1.1 전체 흐름 개요

  

```mermaid

sequenceDiagram

    participant SDK as Client SDK

    participant RTB as RTB Controller

    participant Matcher as TransformerMatcher

    participant Scorer as Scorer

    participant Selector as Selector

    participant Cache as Redis Cache

    participant DB as MySQL (Source of Truth)

  

    Note over SDK, DB: 🎯 현재 구현된 흐름

  

    SDK->>RTB: POST /sdk/decision (blogKey, tags, isHighIntent)

    RTB->>Matcher: findCandidatesByTags(context)

    Matcher->>Cache: getAllCampaigns()

    Cache-->>Matcher: CachedCampaign[]

    Matcher->>Matcher: filterEligibleCampaigns() (ACTIVE, 날짜, deletedAt)

    Matcher-->>RTB: Candidate[]

  

    RTB->>Scorer: scoreCandidates(candidates)

    Scorer-->>RTB: ScoredCandidate[]

  

    RTB->>Selector: selectWinner(scored)

    Selector-->>RTB: {winner, candidates}

  

    RTB->>Cache: setAuctionData(auctionId, {blogId, cost})

    RTB->>DB: saveBidLogs(bidLogs) - WIN/LOSS 기록

    RTB-->>SDK: {auctionId, campaign}

```

  

### 1.2 현재 필터링 로직 (xenova.matcher.ts)


현재 `filterEligibleCampaigns()`에서 검증하는 항목:

```typescript

// 현재 구현된 필터링 (xenova.matcher.ts:110-149)

- deletedAt 검사       ✅ 구현됨

- status === 'ACTIVE'  ✅ 구현됨

- startDate ~ endDate  ✅ 구현됨

- embeddingTags 존재   ✅ 구현됨

- isHighIntent 일치    ✅ 구현됨

```

### 1.3 현재 데이터 흐름 (View/Click)

```mermaid

sequenceDiagram

    participant SDK as BannerAdRenderer

    participant Backend as SDK Controller

    participant Log as LogRepository

    participant Cache as Redis Cache

  

    Note over SDK, Cache: 🎯 View/Click 로깅 흐름

  

    SDK->>Backend: POST /sdk/campaign-view

    Backend->>Cache: getAuctionData(auctionId)

    Cache-->>Backend: {blogId, cost}

    Backend->>Cache: acquireViewIdempotencyKey() - 중복 방지

    Backend->>Log: saveViewLog({auctionId, campaignId, blogId, cost...})

    Backend-->>SDK: {viewId}

  

    SDK->>Backend: POST /sdk/campaign-click

    Backend->>Cache: setClickIdempotencyKey(viewId) - 중복 방지

    Backend->>Log: saveClickLog({viewId})

    Backend-->>SDK: {clickId}

```

---

## 2. 문제점 분석

### 2.1 핵심 문제: 동시 비딩 참여

```mermaid
graph TD

    subgraph "문제 시나리오"

        A[캠페인 A] --> B1[비딩 1 참여]

        A --> B2[비딩 2 참여]

        A --> B3[비딩 3 참여]

    end
```
이렇게 캠페인에 동시에 참여하는 경우 다음과 같은 문제가 발생할 수 있음!!!!

```mermaid

graph TD

    subgraph "현재 상태"

        C1[dailyBudget: 100,000원<br/>dailySpent: 90,000원<br/>maxCpc: 5,000원]

    end

  

    subgraph "문제 발생"

        D1["비딩 1: 검증 통과 (90,000 + 5,000 < 100,000)"]

        D2["비딩 2: 검증 통과 (90,000 + 5,000 < 100,000)"]

        D3["비딩 3: 검증 통과 (90,000 + 5,000 < 100,000)"]

    end

  

    subgraph "결과"

        E["3개 모두 승리 시 → 클릭 3회<br/>실제 지출: 105,000원 (예산 초과! 💥)"]

    end

  

    C1 --> D1 & D2 & D3

    D1 & D2 & D3 --> E

```

  

### 2.2 왜 선제적 Spent 증가가 필요한가?

  

| 시나리오               | 클릭 후 차감 방식                             | 선제적 증가 방식     |
| ------------------ | -------------------------------------- | ------------- |
| 동시 비딩 3회 참여     | 모두 통과 → 예산 초과 위험                   | 1회만 통과 → 안전    |
| 비딩 패배              | 아무 일 없음 → 정상                          | 롤백 필요            |
| 비딩 승리 후 클릭 없음 | 차감 없음 → 정상                             | 롤백 필요            |
| 비딩 성공 후 클릭      | 3개 다 성공 시 기존 예산 초과 -> 치명적 오류 | 기존 값 유지 -> 정상 |

따라서 다음과 같이 필터링 후 선제적으로 Spent값을 증가시키는게 필요하다고 판단!

**필터링 추가**
```
- dailySpent + cpc < dailyBudget

- totalSpent + cpc < totalBudget 
```

**선제적 Spent 증가**
```
dailySpent = cpc + dailySpent

totalSpent = cpc + totalSpent
```

> **결론**: 선제적 Spent 증가는 **방어적 검증**을 위해 필수!

---

## 3. 제안하는 비딩 지출 흐름

### 3.1 전체 흐름 다이어그램

```mermaid
flowchart TD

    subgraph "Phase 1: 비딩 시작"

        A[비딩 요청 수신] --> B{예산 검증}

        B -->|"dailySpent + cpc >= dailyBudget"| C[비딩 참여 불가 ❌]

        B -->|"totalSpent + cpc >= totalBudget"| C

        B -->|검증 통과| D[선제적 Spent 증가 ⚡]

        D --> E[Redis: dailySpent += cpc<br/>Redis: totalSpent += cpc]

        E --> F[비딩 참여]

    end

  

    subgraph "Phase 2: 비딩 결과"

        F --> G{비딩 결과}

        G -->|패배 LOSS| H[Spent 롤백 🔄]

        H --> I[Redis: dailySpent -= cpc<br/>Redis: totalSpent -= cpc]

        I --> J[BidLog 기록 - LOSS]

        G -->|승리 WIN| K[Spent 유지 ✅]

        K --> L[BidLog 기록 - WIN]

        L --> M[배너 노출]

    end

  

    subgraph "Phase 3: 배너 노출 이후"

        M --> N[ViewLog 기록]

        N --> O{사용자 행동}

        O -->|클릭| P[ClickLog 기록 ✅]

        P --> Q[Spent 유지 - 정상 과금]

        O -->|클릭 없음<br/>페이지 이탈| R{TTL 및 <br/> 페이지 아웃 기반 롤백}

        R -->|TTL 만료/page out| S[Spent 롤백 🔄]

        S --> T[Redis: dailySpent -= cpc<br/>Redis: totalSpent -= cpc]

        O -->|X초 내 클릭| P

    end

```

**동기화 전략**

```mermaid
flowchart TD
    subgraph "Phase 4: DB 동기화"

        U[Cron Job<br/>또는<br/>이벤트 기반] --> V{동기화 전략}

        V -->|주기적 배치| W[Redis → DB<br/>Bulk Update]

        V -->|즉시 동기화| X[트랜잭션<br/>Write-Through]

    end
```
  

### 3.2 상세 시퀀스 다이어그램

  

```mermaid

sequenceDiagram

    participant SDK as Client SDK

    participant RTB as RTB Service

    participant Matcher as TransformerMatcher

    participant Cache as Redis Cache

    participant DB as MySQL

    participant TTL as TTL Manager

  

    Note over SDK, TTL: 🎯 선제적 Spent 증가 흐름

  

    SDK->>RTB: POST /sdk/decision

    RTB->>Matcher: findCandidatesByTags(context)

    Matcher->>Cache: getAllCampaigns()

    Cache-->>Matcher: CachedCampaign[] (dailySpent, totalSpent 포함)

  

    loop 각 캠페인에 대해

        Matcher->>Matcher: 예산 검증<br/>(dailySpent + maxCpc < dailyBudget)

        alt 검증 실패

            Matcher-->>Matcher: 후보에서 제외

        else 검증 통과

            Matcher->>Cache: HINCRBY dailySpent += maxCpc

            Matcher->>Cache: HINCRBY totalSpent += maxCpc

            Matcher-->>Matcher: 후보에 추가

        end

    end

  

    Matcher-->>RTB: filteredCandidates[]

    RTB->>RTB: scoreAndSelectWinner()

  

    loop 패배한 캠페인들

        RTB->>Cache: HINCRBY dailySpent -= maxCpc (롤백)

        RTB->>Cache: HINCRBY totalSpent -= maxCpc (롤백)

    end

  

    RTB->>DB: saveBidLogs(WIN/LOSS)

    RTB->>Cache: setAuctionData(auctionId, {cost, campaignId})

    RTB->>TTL: setRollbackTTL(auctionId, campaignId, cost, 60s)

    RTB-->>SDK: {auctionId, campaign}

  

    alt 클릭 발생

        SDK->>RTB: POST /sdk/campaign-click

        RTB->>TTL: cancelRollback(auctionId)

        RTB->>DB: saveClickLog()

        Note over RTB, Cache: Spent 유지 (정상 과금)

    else TTL 만료 및 페이지 아웃 (클릭 없음)

        TTL->>Cache: HINCRBY dailySpent -= cost (롤백)

        TTL->>Cache: HINCRBY totalSpent -= cost (롤백)

        Note over Cache: 클릭 없는 노출은 과금 X

    end

```

  

---

  

## 4. 롤백 시나리오 상세

### 4.1 롤백이 필요한 경우

| 시나리오              | 타이밍      | 롤백 주체   | 로직                   |
| --------------------- | ----------- | ----------- | ---------------------- |
| **비딩 패배**         | 즉시        | RTB Service | `dailySpent -= maxCpc` |
| **클릭 없이 이탈**    | TTL 만료 후 | TTL Manager | `dailySpent -= cost`   |
| **ViewLog 저장 실패** | 즉시        | SDK Service | `dailySpent -= cost`   |

  

### 4.2 롤백 시 주의사항

  

```typescript

// ⚠️ 잘못된 롤백 방식

const rollback = async (campaignId, originalDailySpent) => {

  await cache.set(`campaign:${campaignId}:dailySpent`, originalDailySpent);

  // 문제: 다른 비딩에서 증가된 값을 덮어씀!

};

  

// ✅ 올바른 롤백 방식

const rollback = async (campaignId, cpc) => {

  await cache.hincrby(`campaign:${campaignId}`, 'dailySpent', -cpc);

  await cache.hincrby(`campaign:${campaignId}`, 'totalSpent', -cpc);

  // 증감 연산으로 다른 비딩과 독립적
};

```
- 매우 중요한 지점. 자신이 미래 지출로써 가져온 만큼의 돈을 다시 돌려주면 됨!
- 자신이 가져오기 시점의 돈으로 세팅하면 안 됨. 이 사이에 캠페인이 다른 비딩에 참여할 수 있기 때문
  

### 4.3 Redis 원자적 연산 활용

```lua

-- EVAL script for atomic budget check + increment

local campaignKey = KEYS[1]

local cpc = tonumber(ARGV[1])

local dailyBudget = tonumber(ARGV[2])

local totalBudget = tonumber(ARGV[3])

local dailySpent = tonumber(redis.call('HGET', campaignKey, 'dailySpent')) or 0

local totalSpent = tonumber(redis.call('HGET', campaignKey, 'totalSpent')) or 0

-- 예산 검증

if dailySpent + cpc > dailyBudget then

  return 0  -- 일일 예산 초과

end

if totalSpent + cpc > totalBudget then

  return 0  -- 총 예산 초과

end

-- 원자적으로 증가

redis.call('HINCRBY', campaignKey, 'dailySpent', cpc)

redis.call('HINCRBY', campaignKey, 'totalSpent', cpc)

return 1  -- 성공
```

---

## 5. DB 동기화 전략

### 5.1 문제: Redis ↔ MySQL 정합성

```mermaid

graph LR

    subgraph "Redis (Hot Data)"

        R1[dailySpent: 95,000]

        R2[totalSpent: 450,000]

    end

  

    subgraph "MySQL (Source of Truth)"

        M1[daily_spent: 80,000]

        M2[total_spent: 400,000]

    end

  

    R1 -.->|"정합성 깨짐 ⚠️"| M1

    R2 -.->|"정합성 깨짐 ⚠️"| M2

```

  

### 5.2 동기화 전략 비교

| 전략                    | 장점        | 단점          | 적합 시나리오    |
| ----------------------- | ----------- | ------------- | ---------------- |
| **Write-Through**       | 즉시 일관성 | RTB 성능 저하 | 소규모 트래픽    |
| **Write-Behind (배치)** | 성능 최적   | 일시적 불일치 | 대규모 트래픽 ✅ |
| **Event-Driven**        | 비동기 처리 | 복잡도 증가   | 마이크로서비스   |

### 5.3 채택: Write-Behind (주기적 배치)

```mermaid

sequenceDiagram

    participant Redis as Redis Cache

    participant Cron as Cron Job

    participant DB as MySQL

  

    Note over Redis, DB: 🎯 Cron 기반 주기적 동기화 (예: 1분마다)

  

    loop 매 1분마다

        Cron->>Redis: SCAN campaign:* (모든 캠페인 조회)

        Redis-->>Cron: [{id, dailySpent, totalSpent}, ...]

  

        Cron->>Cron: 변경된 캠페인만 필터링

  

        Cron->>DB: BEGIN TRANSACTION

        Cron->>DB: UPDATE campaigns SET<br/>daily_spent = ?, total_spent = ?<br/>WHERE id IN (...)

        Cron->>DB: COMMIT

  

        Note over Cron: 동기화 완료 로그

    end

```

why? -> write-through 방식이든 caching first 방식이든 요청마다 db에 트랜젝션하면 쓰기 연산이 많은 비딩 특성상 캐싱의 성능상 이점을 전혀~ 얻을 수가 없음
  

### 5.4 ClickLog 기반 최종 정합성

> **실제 과금 기준은 ClickLog!**

```sql

-- 일일 정산 시 ClickLog 기반으로 실제 spent 계산

SELECT

  c.id as campaign_id,

  SUM(vl.cost) as actual_daily_spent

FROM campaigns c

JOIN view_logs vl ON vl.campaign_id = c.id

JOIN click_logs cl ON cl.view_id = vl.id

WHERE DATE(cl.created_at) = CURDATE()

GROUP BY c.id;

  

-- Redis spent와 비교하여 불일치 시 보정

UPDATE campaigns c

JOIN (위 쿼리 결과) actual ON c.id = actual.campaign_id

SET c.daily_spent = actual.actual_daily_spent;

  

-- Redis도 동기화

-- Redis dailySpent를 actual_daily_spent로 보정

```

  

### 5.5 정합성 불일치 분석 및 안전성 보장

  

#### 5.5.1 핵심 원리!!!!!!: Redis >= DB (단방향 불일치)

  

선제적 Spent 증가 설계로 인해, **Redis dailySpent는 항상 DB보다 크거나 같음**:

```mermaid

graph LR

    subgraph "정상 흐름"

        A["비딩 참여<br/>Redis += cpc"] --> B["비딩 승리<br/>Redis 유지"]

        B --> C["클릭 발생<br/>ClickLog 기록"]

        C --> D["일일 정산<br/>DB = Redis"]

    end

  

    subgraph "롤백 흐름"

        E["비딩 패배<br/>Redis -= cpc"] --> F["Redis < 이전 값"]

        G["클릭 없음<br/>TTL 만료"] --> H["Redis -= cpc"]

    end

  

    style A fill:#e1f5ff

    style B fill:#e1f5ff

    style C fill:#d4edda

    style D fill:#d4edda

    style E fill:#fff3cd

    style F fill:#fff3cd

    style G fill:#fff3cd

    style H fill:#fff3cd

```

  

**왜 Redis >= DB 만 발생하는가?**

| 구분                | Redis           | DB            | 불일치 방향 |
| ------------------- | --------------- | ------------- | ----------- |
| 비딩 참여 직후      | `+= cpc` (즉시) | 변화 없음     | Redis > DB  |
| 비딩 승리 → ViewLog | 유지            | 변화 없음     | Redis > DB  |
| 클릭 발생           | 유지            | ClickLog 기록 | Redis >= DB |
| Cron 동기화 전      | 최신 값         | 지연된 값     | Redis >= DB |
| Cron 동기화 후      | 최신 값         | 동기화됨      | Redis = DB  |

#### 5.5.2 안전성 보장 원리

> **Redis > DB 불일치는 안전한 방향!** but Why?!?!

```typescript

// 비딩 참여 검증 시

const canBid = (campaign: CachedCampaign, cpc: number) => {

  // Redis dailySpent = 95,000 (선제적 증가로 높음)

  // DB daily_spent = 85,000 (아직 동기화 안됨)

  
  // Redis 기준으로 검증 (더 보수적)

  if (campaign.dailySpent + cpc >= campaign.dailyBudget) {

    return false; // 비딩 참여 불가

  }

  // DB가 낮아도 Redis가 높으면 차단됨
  // → 예산 초과 절대 불가능 ✅
};

```
- 즉, 정합성 불일치 문제가 발생해도 Redis가 더 높은 값을 유지할 수 밖에 없는 단뱡항 정합성 불일치 
- 따라서 실제 db에 기록된 값보다 더 많이 비딩이 일어날 일이 없음! -> 돈이 초과할 일이 없음
- Redis로 더 증가된 값은 clickLog를 통한 동기화로 해결하면 됨
  


**구체적 시나리오**:

| Redis dailySpent | DB daily_spent | dailyBudget | cpc   | 비딩 가능? | 실제 안전성   |
| ---------------- | -------------- | ----------- | ----- | ---------- | ------------------------------ |
| 95,000           | 85,000         | 100,000     | 5,000 | ✅ 가능    | ✅ 안전 (100,000 안 넘음)      |
| 97,000           | 85,000         | 100,000     | 5,000 | ❌ 차단    | ✅ 안전 (더 보수적)            |
| 85,000           | 95,000         | 100,000     | 5,000 | ✅ 가능    | ⚠️ 위험 (이 경우는 발생 불가!) |

  
-> 세 번째 경우(Redis < DB)는 **설계상 절대 발생하지 않음**
-> 진짜 예측 불가능한 오류가 발생하지 않는 이상

#### 5.5.3 추가 불일치 시나리오
| 시나리오             | Redis vs DB  | 원인                          | 영향                    | 해결 방법    |
| -------------------- | ------------ | ----------------------------- | ----------------------- | ------------------ |
| **Cron 동기화 지연** | Redis > DB   | 비딩 증가 후 동기화 전        | 안전 (보수적 차단)      | 주기적 동기화      |
| **롤백 미반영**      | Redis > DB   | TTL 롤백 후 동기화 전         | 안전 (일시적 과다 차감) | 일일 정산 보정     |
| **로그 배치 지연**   | Redis > DB   | ViewLog/ClickLog 배치 처리 중 | 안전 (과다 차감 상태)   | 배치 완료 후 정산  |
| **Redis 장애 복구**  | Redis < 최신 | Redis 재시작 시               | ⚠️ 주의                 | DB에서 full reload |
| **수동 DB 수정**     | Redis ≠ DB   | 관리자 직접 수정              | ⚠️ 주의                 | 수동 Redis 동기화  |

> !!!!!! 🚫🚫‼️❕‼️⁉️ 그러나 이 장애 대응 시나리오는 시간 관계 상 고려 해뒀다~ 이야기만 하고 구현까지 가는 건 힘들 거 같음
> 생각 했다는 거에 의의를 두면 될 듯 


#### 5.5.4 ClickLog 정산의 역할 (시간 가능하면)


**핵심**: ClickLog는 **절대적 진실(Source of Truth)**

```mermaid

flowchart TD

    subgraph "일일 정산 (매일 자정)"

        A[ClickLog에서<br/>실제 과금액 집계] --> B{Redis와 비교}

        B -->|Redis > 실제| C[과다 차감 발견]

        B -->|Redis = 실제| D[정합성 OK]

        B -->|Redis < 실제| E[⚠️ 오류 발생<br/>발생 불가!]

  

        C --> F[Redis 보정<br/>dailySpent = 실제값]

        F --> G[DB 업데이트]

        D --> G

        E --> H[알림 + 로그<br/>긴급 조사 필요]

    end

```

  
**보정 쿼리**:

```typescript

// 일일 정산 로직 (매일 0시 실행)

const reconcileDailySpent = async () => {

  // 1. ClickLog 기반 실제 과금액 계산

  const actualSpent = await db.query(`

    SELECT

      vl.campaign_id,

      SUM(vl.cost) as actual_spent

    FROM view_logs vl

    INNER JOIN click_logs cl ON cl.view_id = vl.id

    WHERE DATE(vl.created_at) = CURDATE() - INTERVAL 1 DAY

    GROUP BY vl.campaign_id

  `);

  

  for (const { campaign_id, actual_spent } of actualSpent) {

    // 2. Redis 값 조회

    const redisSpent = await cache.hget(

      `campaign:${campaign_id}`,

      'dailySpent'

    );

  

    if (redisSpent > actual_spent) {

      // 과다 차감 → 보정

      logger.warn(

        `Campaign ${campaign_id} 과다 차감 발견: Redis=${redisSpent}, Actual=${actual_spent}`

      );

      await cache.hset(`campaign:${campaign_id}`, 'dailySpent', actual_spent);

    } else if (redisSpent < actual_spent) {

      // ⚠️ 이론상 발생 불가! 긴급 알림

      logger.error(

        `🚨 CRITICAL: Campaign ${campaign_id} 예산 초과 발견! Redis=${redisSpent}, Actual=${actual_spent}`

      );

      // Slack 알림, 온콜 알림 등

    }

  

    // 3. DB 업데이트

    await db.query(

      `

      UPDATE campaigns

      SET daily_spent = ?

      WHERE id = ?

    `,

      [actual_spent, campaign_id]

    );

  }

};

```

  

#### 5.5.5 로그 배치 처리 시 고려사항

Bid-Log는 배치처리해도 문제가 없으나 돈의 소모와 연관된 ViewLog/ClickLog 배치처리는 고민이 됨

#### AI 답변

> **Q**: ViewLog/ClickLog를 배치로 처리하면 정산이 지연되는데 괜찮은가?

**A**: 문제없음! 오히려 더 안전함.

```mermaid

timeline

    title 로그 배치 처리 시 타임라인

    0초: 비딩 승리 → Redis dailySpent += 5000

    1초: ViewLog 큐에 푸시 (아직 DB 기록 X)

    10초: 사용자 클릭 → ClickLog 큐에 푸시

    60초: 배치 처리 시작 (ViewLog/ClickLog → DB)

    61초: DB에 로그 기록 완료

    자정: 일일 정산 → Redis 보정

```

**장점**:

- 배치 처리 중에도 Redis는 이미 차감 상태 → 중복 비딩 방지
- 배치 완료 후 정산하면 정합성 맞춰짐
- 성능 향상 (DB 부하 감소)


**단점**:
- 정산까지 Redis가 과다 차감 상태 유지
- 하지만 **안전한 방향**!!!이므로 문제없음

> 저는 더 돈의 관리 방식에 있어서 더 보수적으로 접근하는게 맞다고 생각합니다.


## 6. 클릭 미발생 롤백 메커니즘 (SDK Beacon + TTL 백업)

### 6.1 방식 비교 및 선택

| 방식                      | 장점                       | 단점                              | 적합도      |
| ------------------------- | -------------------------- | --------------------------------- | ----------- |
| **TTL 단독**              | 서버 구현 간단             | 사용자가 페이지에 있어도 만료됨   | ❌ 부적합   |
| **SDK 폴링**              | 정확한 상태 파악           | 네트워크 부하, 복잡도             | ⚠️ 과도함   |
| **SDK Beacon**            | 페이지 이탈 시점 정확 감지 | 브라우저 강제 종료 시 미전송 가능 | ⭕ 적합     |
| **SDK Beacon + TTL 백업** | 정확성 + 신뢰성            | 약간의 복잡도                     | ✅ **최적** |

  

> **결론**: SDK Beacon을 주력으로, TTL을 백업(페일세이프)으로 사용!


### 6.2 전체 흐름 다이어그램

```mermaid

flowchart TD

    subgraph "SDK (BannerAdRenderer)"

        A[광고 렌더링 완료] --> B['beforeunload' 이벤트 등록]
        B --> C[ViewLog 기록 </br> → viewId 수신]
        C --> D{사용자 행동}

        D -->|클릭| E[ClickLog 기록]
        E --> F['hasClicked = true']
        F --> G[페이지 이탈해도 Beacon 안 보냄]

        D -->|2차 광고 요청| H{클릭 여부 확인}
        H -->|클릭 없음| I['POST /sdk/campaign-dismiss' Beacon]
        H -->|클릭 있음| J[아무것도 안 함]

        D -->|페이지 이탈| K{클릭 여부 확인}
        K -->|클릭 없음| L[navigator.sendBeacon 호출]
        L --> M[POST /sdk/campaign-dismiss]
        K -->|클릭 있음| N[아무것도 안 함]
    end

    subgraph "Backend (SDK Controller)"
        M --> O[롤백 정보 조회]
        O --> P[Redis: dailySpent -= cost]
        P --> Q[TTL 키 삭제]
    end
```

혹시 모를 이벤트 미발생 상황을 방지하게 위해서 TTL 값도 설정!!
```mermaid
flowchart TD
    subgraph "TTL 백업 (Failsafe)"

        R[ViewLog 저장 시<br/>TTL 키 생성 30분] --> S{30분 이내<br/>Click 또는 Dismiss?}

        S -->|예| T[TTL 키 삭제]

        S -->|아니오 - TTL 만료| U[Keyspace Notification]

        U --> V[롤백 Worker 실행]

        V --> W[dailySpent -= cost]

    end
```
  

### 6.3 SDK 구현 (BannerAdRenderer.ts 수정)

현재 코드에 **최소한의 변경**으로 구현:

```typescript

// BannerAdRenderer.ts

export class BannerAdRenderer implements AdRenderer {

  private currentViewId: number | null = null;

  private currentAdUrl: string | null = null;

  private currentCampaignId: string | null = null; // 🆕 추가

  private hasClicked: boolean = false;             // 🆕 추가


  constructor(private readonly blogKey: string) {

    // 🆕 페이지 이탈 감지 등록
    this.setupBeforeUnloadHandler();
  }

  // 🆕 페이지 이탈 시 Beacon 전송
  private setupBeforeUnloadHandler(): void {
    window.addEventListener('beforeunload', () => {
      this.sendDismissBeacon();
    });

    // visibilitychange로 탭 닫기도 감지 (보조)
    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'hidden' && !this.hasClicked && this.currentViewId) {
        this.sendDismissBeacon();
      }
    });
  }

  // 🆕 클릭 미발생 알림 전송
  private sendDismissBeacon(): void {
    if (this.hasClicked || !this.currentViewId) {
      return; // 클릭했거나 viewId 없으면 무시
    }

    const payload = JSON.stringify({
      viewId: this.currentViewId,
      blogKey: this.blogKey,
    });

    // sendBeacon: 페이지 닫혀도 전송 보장
    navigator.sendBeacon(
      `${API_BASE_URL}/sdk/campaign-dismiss`,
      new Blob([payload], { type: 'application/json' })
    );

    console.log('[BoostAD SDK] Dismiss beacon 전송:', this.currentViewId);
  }

  // 기존 render 메서드 수정
  render(campaign: Campaign | null, container: HTMLElement, ...): void {
    // ... 기존 코드 ...

    if (campaign) {
      this.currentAdUrl = campaign.url;
      this.currentCampaignId = campaign.id; // 🆕 저장
      this.hasClicked = false;               // 🆕 초기화
      // ... 기존 코드 ...
    }
  }

  // 기존 handleAdClick 수정
  private async handleAdClick(): Promise<void> {
    this.hasClicked = true; // 🆕 클릭 플래그 설정
    // ... 기존 ClickLog 기록 코드 ...
  }
}
```

  

### 6.4 2차 광고 요청 시 롤백 (BoostAdSDK.ts)

고의도 사용자 감지로 2차 광고 요청 시, 1차 광고 클릭이 없었다면 롤백:

```typescript

// BoostAdSDK.ts

private async requestSecondAdAutoMode(tags: Tag[], postUrl: string): Promise<void> {

  if (this.hasRequestedSecondAd) return;

  this.hasRequestedSecondAd = true;

  

  // 🆕 1차 광고 클릭 없이 2차 광고 요청 → Dismiss 알림
  if (this.adRenderer instanceof BannerAdRenderer) {
    (this.adRenderer as any).sendDismissBeacon();
  }

  // 1차 광고 제거
  document.getElementById('boostad-first-ad')?.remove();

  // 2차 광고 요청...
}
```

  

### 6.5 Backend 구현 (SDK Controller)

#### 6.5.1 새 엔드포인트 추가

```typescript

// sdk.controller.ts

  

// 🆕 클릭 미발생 알림 (Dismiss) 엔드포인트

@Public()

@Post('campaign-dismiss')

async recordDismiss(@Body() dto: CreateDismissDto) {

  await this.sdkService.recordDismiss(dto);

  return successResponse(null, '롤백 처리 완료');

}

```

  

#### 6.5.2 DTO 정의

  

```typescript

// dto/create-dismiss.dto.ts

export class CreateDismissDto {

  @IsNumber()

  viewId: number;

  

  @IsString()

  blogKey: string;

}

```

  

#### 6.5.3 Service 구현

  

```typescript

// sdk.service.ts

  

async recordDismiss(dto: CreateDismissDto): Promise<void> {

  const { viewId } = dto;

  

  // 1. 이미 클릭된 경우 무시

  const isClicked = await this.cacheRepository.hasClickIdempotencyKey(viewId);

  if (isClicked) {

    return; // 클릭됐으면 롤백 불필요

  }

  

  // 2. 롤백 정보 조회

  const rollbackInfo = await this.cacheRepository.getRollbackInfo(viewId);

  if (!rollbackInfo) {

    return; // 이미 롤백됐거나 정보 없음

  }

  

  const { campaignId, cost } = rollbackInfo;

  

  // 3. Spent 롤백

  await this.campaignCacheRepository.decrementSpent(campaignId, cost);

  

  // 4. 롤백 정보 삭제 (중복 롤백 방지)

  await this.cacheRepository.deleteRollbackInfo(viewId);

  

  console.log(`[SDK] Dismiss 롤백 완료: viewId=${viewId}, campaignId=${campaignId}, cost=${cost}`);

}

```

  

### 6.6 Redis 키 설계

  

```

# 롤백 대기 정보 (viewId 기준, TTL 30분)

rollback:view:{viewId}

{

  "campaignId": "uuid",

  "cost": 5000,

  "createdAt": "2026-01-31T12:00:00Z"

}

  

# 라이프사이클

1. ViewLog 저장 시 생성 (TTL 30분)

2. ClickLog 저장 시 삭제 → 롤백 불필요

3. Dismiss 수신 시 삭제 → 롤백 수행 후 삭제

4. TTL 만료 시 → Keyspace Notification → 롤백 수행

```

  

### 6.7 TTL 백업 메커니즘 (Failsafe)

SDK Beacon이 전송되지 않는 경우 (브라우저 강제 종료, 네트워크 오류 등):

```mermaid

sequenceDiagram

    participant SDK as Client SDK

    participant Backend as Backend

    participant Redis as Redis

    participant Worker as TTL Worker

  

    Note over SDK, Worker: 🎯 정상 케이스: SDK Beacon 수신

  

    SDK->>Backend: POST /sdk/campaign-view

    Backend->>Redis: SET rollback:view:{viewId} TTL=5분

  

    SDK->>Backend: POST /sdk/campaign-dismiss (Beacon)

    Backend->>Redis: HINCRBY dailySpent -= cost

    Backend->>Redis: DEL rollback:view:{viewId}

  

    Note over SDK, Worker: 🚨 예외 케이스: Beacon 미수신 (브라우저 강제 종료)

  

    Redis->>Worker: __keyevent@0__:expired (5분 후)

    Worker->>Redis: GET backup:rollback:view:{viewId}

    Worker->>Redis: HINCRBY dailySpent -= cost

    Note over Worker: 백업으로 롤백 수행

```

  

#### TTL 백업 구현

```typescript

// ViewLog 저장 시 롤백 정보 저장
async saveViewLog(dto: SaveViewLogDto): Promise<number> {

  const viewId = await this.logRepository.saveViewLog(dto);

  // 롤백 정보 저장 (TTL 5분)
  await this.cacheRepository.setRollbackInfo(viewId, {

    campaignId: dto.campaignId,

    cost: dto.cost,

    createdAt: new Date().toISOString(),

  }, 300); // 5분 TTL


  // 백업 정보도 저장 (TTL 없음 - 만료 후 조회용)
  await this.cacheRepository.setRollbackBackup(viewId, {

    campaignId: dto.campaignId,

    cost: dto.cost,

  });

  return viewId;
}

  

// ClickLog 저장 시 롤백 정보 삭제

async saveClickLog(dto: CreateClickLogDto): Promise<number | null> {

  // 기존 로직...

  // 롤백 정보 삭제 (클릭됐으므로 롤백 불필요)

  await this.cacheRepository.deleteRollbackInfo(dto.viewId);

  await this.cacheRepository.deleteRollbackBackup(dto.viewId);

  return clickId;

}
```

  

### 6.8 시나리오별 처리 정리

| 시나리오                      | 트리거             | 롤백 주체     | 동작                          |
| ----------------------------- | ------------------ | ------------- | ----------------------------- |
| **광고 클릭**                 | 사용자 클릭        | 없음          | ClickLog 기록, 롤백 정보 삭제 |
| **페이지 이탈 (클릭 없음)**   | `beforeunload`     | SDK Beacon    | Dismiss API → 롤백            |
| **탭 닫기**                   | `visibilitychange` | SDK Beacon    | Dismiss API → 롤백            |
| **2차 광고 요청 (클릭 없음)** | 고의도 감지        | SDK 직접 호출 | Dismiss API → 롤백            |
| **브라우저 강제 종료**        | TTL 만료           | TTL Worker    | 백업 정보로 롤백              |
| **네트워크 오류**             | TTL 만료           | TTL Worker    | 백업 정보로 롤백              |

### 6.9 구현 우선순위!!!! (최소 변경 원칙)

**필수 (MVP)**:

1. `BannerAdRenderer`에 `beforeunload` + `sendBeacon` 추가

2. `POST /sdk/campaign-dismiss` 엔드포인트 추가

3. `rollback:view:{viewId}` Redis 키 관리

> **권장 (안정성 강화)**: 4. ⚠️ `visibilitychange` 이벤트 보조 감지 5. ⚠️ 2차 광고 요청 시 Dismiss 호출


**백업 (Failsafe)**: 
- TTL 만료 Keyspace Notification 설정 
- 롤백 Worker 구현

---

## 7. 구현 체크리스트

### Phase 1: 예산 필터링 추가 

- [ ] `TransformerMatcher.filterEligibleCampaigns()` 확장

- [ ] `dailySpent + maxCpc < dailyBudget` 검증 추가

- [ ] `totalSpent + maxCpc < totalBudget` 검증 추가

  

### Phase 2: 선제적 Spent 증가 

- [ ] `CampaignCacheRepository.incrementSpent(campaignId, cpc)` 메서드 추가

- [ ] `CampaignCacheRepository.decrementSpent(campaignId, cpc)` 메서드 추가

- [ ] Lua Script 작성 (원자적 검증+증가)

- [ ] Matcher에서 검증 통과 시 호출


### Phase 3: 비딩 패배 롤백 

- [ ] `RTBService.runAuction()` 내 롤백 로직 추가

- [ ] 패배 캠페인 리스트 순회하며 `decrementSpent()` 호출


### Phase 4: SDK Beacon 클릭 롤백 (MVP) 

**SDK 측:**

- [ ] `BannerAdRenderer`에 `hasClicked` 플래그 추가

- [ ] `beforeunload` 이벤트 리스너 등록

- [ ] `sendDismissBeacon()` 메서드 구현 (`navigator.sendBeacon`)

- [ ] `handleAdClick()`에서 `hasClicked = true` 설정

  
**Backend 측:**

- [ ] `CreateDismissDto` 정의

- [ ] `POST /sdk/campaign-dismiss` 엔드포인트 추가

- [ ] `SdkService.recordDismiss()` 구현

- [ ] `CacheRepository.setRollbackInfo(viewId, info, ttl)` 메서드 추가

- [ ] `CacheRepository.getRollbackInfo(viewId)` 메서드 추가

- [ ] `CacheRepository.deleteRollbackInfo(viewId)` 메서드 추가

  

**Redis:** (일단 구상만)

- [ ] `rollback:view:{viewId}` 키 설계


### Phase 5: TTL 백업 (Failsafe) (일단 구상만)

- [ ] `CacheRepository.setRollbackBackup(viewId, info)` 메서드 추가

- [ ] Keyspace Notification 설정 (`notify-keyspace-events Ex`)

- [ ] 만료 이벤트 구독 Worker 구현

- [ ] 롤백 Worker에서 백업 정보 조회 후 롤백 수행

  

### Phase 6: 안정성 강화  

  

- [ ] `visibilitychange` 이벤트 보조 감지

- [ ] 2차 광고 요청 시 `sendDismissBeacon()` 호출

- [ ] 중복 Beacon 방지 로직 (이미 dismiss된 viewId 스킵)

  

### Phase 7: DB 동기화 (일단 구상만)

- [ ] Cron Job 구현 (1분 주기 동기화)

- [ ] `CampaignRepository.bulkUpdateSpent()` 메서드 추가

- [ ] 일일 정산 로직 구현 (ClickLog 기반 최종 검증)

  

### Phase 8: 테스트

- [ ] 동시 비딩 시나리오 테스트

- [ ] SDK Beacon 전송 검증 (페이지 이탈, 탭 닫기)

- [ ] 롤백 정합성 테스트

- [ ] TTL 백업 동작 테스트 (강제 종료 시뮬레이션)

- [ ] DB 동기화 정합성 테스트

---

## 8. 캐싱 아키텍처와의 통합

### 8.1 기존 캐싱 전략과의 관계

| 작업            | 기존 전략                 | Spent 흐름 추가            |
| --------------- | ------------------------- | -------------------------- |
| Campaign Create | DB First → Redis          | Spent 초기값 0             |
| Campaign Update | Redis PAUSED → DB → Redis | Spent 유지                 |
| Campaign Delete | Redis First               | Spent 무관                 |
| Cron 예산 리셋  | DB First → Redis          | dailySpent = 0             |
| **RTB 비딩**    | ❌                        | **Redis 우선 증감**        |
| **클릭 과금**   | ❌                        | **Redis 유지 + DB 동기화** |

### 8.2 Redis 데이터 구조

```json

campaign:{id} (JSON, TTL 60초)

{

  "id": "uuid",

  "userId": 123,

  "title": "광고 제목",

  "maxCpc": 5000,

  "dailyBudget": 100000,

  "totalBudget": 1000000,

  "dailySpent": 50000,       // ⚡ 실시간 갱신 필요!

  "totalSpent": 200000,      // ⚡ 실시간 갱신 필요!

  "lastResetDate": "...",

  "status": "ACTIVE",

  "embeddingTags": {...},

  ...

}

```


---

## 9. 결론

### 9.1 핵심 설계 원칙

1. **방어적 예산 검증**: 비딩 참여 전 선제적 Spent 증가

2. **원자적 연산**: Redis HINCRBY/Lua Script로 동시성 안전

3. **단순한 롤백**: 증감 연산으로 독립적 롤백

4. **최종 정합성**: ClickLog 기반 일일 정산으로 DB 보장


### 9.2 Trade-off


| 항목           | 현재 방식 (클릭 후 차감) | 제안 방식 (선제적 증가) |
| -------------- | ------------------------ | ----------------------- |
| 예산 초과 위험 | ⚠️ 높음                  | ✅ 낮음                 |
| 구현 복잡도    | ✅ 낮음                  | ⚠️ 중간                 |
| RTB 성능       | ✅ 최적                  | ⚠️ 약간 오버헤드        |
| 정합성         | ⚠️ 약함                  | ✅ 강함                 |


### 9.3 후속 작업

- [ ] 상세 API 스펙 정의

- [ ] 에러 핸들링 전략 (롤백 실패 시)

- [ ] 모니터링/알림 설계

- [ ] 부하 테스트 계획
