# Campaign & Blog 캐싱 최종 아키텍처

## 📋 문서 개요

**목적**: BoostAD 프로젝트의 Campaign 및 Blog 데이터 Redis 캐싱 구현  
**작성자**: tomass22
**작성일**: 2026-02-01
**버전**: v4.0 Final (구현 완료)  

이 문서는 BoostAD RTB 시스템의 캐싱 아키텍처를 정의합니다. RTB(Real-Time Bidding)는 100ms 이내 응답이 필수이며, 이를 위해 Campaign과 Blog 데이터를 Redis에 캐싱하여 빠른 조회를 보장합니다.

**v4 Final 핵심 특징**:

|기능|상태|설명|
|---|---|---|
|Event-Based 초기화|✅ 구현 완료|OnModuleInit 순서 문제 해결|
|태그별 임베딩 구조|✅ 구현 완료|`embeddingTags: { [tagName]: number[] }`|
|블로그 임베딩 제거|✅ 구현 완료|불필요한 로직 정리|
|Redis Vector DB 제거|✅ 구현 완료|인프라 단순화 (v3 → v4)|
|Campaign CUD 캐싱|✅ 구현 완료|하이브리드 전략|
|Blog Create 캐싱|✅ 구현 완료|DB First 전략|
|Cron Job Redis 동기화|✅ 구현 완료|정합성 보장|

---

## 1. 배경 및 문제 인식

### 1.1 현재 상황

RTB 시스템에서 비딩 요청이 들어오면 다양한 데이터를 조회해야 합니다. MySQL만으로는 응답 시간 요구사항을 충족하기 어렵기 때문에, 자주 조회되면서 변경이 적은 데이터를 Redis에 캐싱하는 전략을 채택했습니다.

```mermaid
flowchart TD
    subgraph 비딩요청["요청 1건당 필요한 데이터"]
        A[Campaign 정보] --> A1[수백~수천 개 조회]
        B[Blog 정보] --> B1[1개 조회 - 존재 확인]
        C[벡터 유사도 계산] --> C1[Campaign 태그 수만큼 반복]
        D[예산 체크] --> D1[Campaign 수만큼 반복]
    end

    subgraph 문제점["문제점"]
        P1[MySQL만 사용 시 수백ms 소요]
        P2[RTB는 100ms 이내 응답 필수]
        P3[Campaign/Blog는 자주 조회됨]
    end

    비딩요청 --> 문제점
    문제점 --> S[해결책: Redis 캐싱]
```

### 1.2 목표

캐싱을 통해 달성하고자 하는 핵심 목표입니다. 빠른 응답과 데이터 정합성, 두 가지를 모두 만족해야 합니다.

- ✅ 비딩 응답 시간 < 100ms
- ✅ Campaign/Blog 조회를 Redis로 (1ms 이하)
- ✅ 벡터 임베딩 미리 계산해서 캐싱 (태그별)
- ✅ DB와 Redis 정합성 유지
- ✅ 캐시 미스 0% (전체 캐싱 전략)

### 1.3 인프라 환경

네이버 클라우드에 Redis 전용 서버를 구축하여 운영합니다. 8GB 메모리로 현재 예상 데이터량(~500MB)을 충분히 수용할 수 있습니다.

```
Redis 서버: 네이버 클라우드 전용 서버
메모리: 8GB
예상 사용량: ~500MB (여유 충분)
벡터 모델: all-MiniLM-L6-v2 (384차원)
```

---

## 2. 전체 아키텍처 개요

### 2.1 핵심 구성 요소

시스템은 NestJS 애플리케이션, Redis 캐시, MySQL(Source of Truth), BullMQ 워커로 구성됩니다. 서비스 계층에서 캐시 레포지토리 인터페이스를 통해 Redis와 통신하며, 실제 데이터의 원본은 항상 MySQL에 유지됩니다.

```mermaid
flowchart TB
    subgraph NestJS["NestJS Application"]
        CS[Campaign Service]
        BS[Blog Service]
        RS[RTB Service]
        
        CS --> CR[CampaignCacheRepository]
        BS --> BR[BlogCacheRepository]
        RS --> CR
        RS --> BR
    end

    subgraph Redis["Redis (Cache)"]
        RJ[JSON Structure]
        RE[exists sets]
    end

    subgraph MySQL["MySQL (Source of Truth)"]
        TB[(Campaign / Blog / User / Tag / Logs)]
    end

    subgraph BullMQ["BullMQ + EmbeddingWorker"]
        EW[generate-campaign-embedding<br/>태그별 임베딩 생성]
    end

    CR --> Redis
    BR --> Redis
    CS --> MySQL
    BS --> MySQL
    CS --> BullMQ
    EW --> CR
```

### 2.2 초기화 흐름 (Event-Based)

서버 시작 시 초기화 순서가 매우 중요합니다. ML 모델이 완전히 로딩된 후에 캐싱과 임베딩 생성이 시작되어야 합니다. 이를 위해 EventEmitter를 사용하여 명시적인 순서를 보장합니다.

```mermaid
sequenceDiagram
    autonumber
    participant X as XenovaMLEngine
    participant E as EventEmitter
    participant C as CampaignService
    participant B as BlogService
    participant R as Redis
    participant W as EmbeddingWorker

    Note over X: onApplicationBootstrap()
    X->>X: all-MiniLM-L6-v2 모델 로딩 (384차원)
    X->>X: modelReady = true
    X->>E: emit('ml.model.ready')
    
    E->>C: @OnEvent('ml.model.ready')
    E->>B: @OnEvent('ml.model.ready')
    
    par 병렬 초기 로딩
        C->>R: loadAllCampaigns()
        B->>R: loadAllBlogs()
    end
    
    C->>W: 임베딩 큐 추가
    W->>W: 태그별 임베딩 생성
    W->>R: embeddingTags 저장
```

> **📌 버전별 변경사항 (초기화 방식)**
> 
> |버전|방식|문제점|
> |---|---|---|
> |v1~v3|`OnModuleInit`|NestJS 모듈 초기화 순서 보장 안 됨 → 모델 로딩 전 임베딩 시도 실패|
> |**v4**|`Event-Based`|EventEmitter2로 명시적 순서 보장 ✅|

---

## 3. 핵심 고민사항 및 결정

### 고민 1: MySQL과 Redis를 어떻게 연결할까?

데이터 동기화 방식을 결정해야 했습니다. CDC(Change Data Capture) 같은 고급 기술도 검토했지만, 초기 프로젝트에서는 오버엔지니어링이라 판단했습니다. NestJS 코드에서 직접 제어하면 디버깅도 쉽고 비즈니스 로직과 통합 관리가 가능합니다.

**선택지**

1. MySQL → Redis 직접 연결 (CDC, Debezium)
2. **NestJS 로직 경유** ⭐
3. 읽기 시점에 캐싱 (Lazy Loading)

**결정**: **NestJS 로직 경유**

**근거**

- ✅ 세밀한 제어 가능 (image 제외, 임베딩 생성 등)
- ✅ 비즈니스 로직과 캐싱 로직 통합 관리
- ✅ 디버깅 쉬움 (코드로 추적)
- ✅ 인프라 단순 (MySQL + Redis + NestJS만)
- ❌ CDC는 초기 프로젝트에 오버엔지니어링

---

### 고민 2: 어떤 데이터를 캐싱할까?

모든 데이터를 캐싱하면 메모리 낭비이고, 너무 적게 캐싱하면 성능 이점이 없습니다. 조회 빈도와 변경 빈도를 기준으로 캐싱 대상을 선정했습니다.

**검토 대상**

|테이블|캐싱 여부|판단 근거|
|---|---|---|
|Campaign|✅ 필수|비딩마다 조회, 예산 관리 실시간|
|Blog|✅ 필수|존재 확인 빈번|
|User|⚠️ 부분|balance_hint만 (TTL 10초)|
|Tag 관련|❌ 불필요|임베딩 생성 시에만 사용|
|Log 테이블|❌ 불필요|쓰기 전용|

**결정**: **Campaign + Blog만 캐싱**

---

### 고민 3: 서버 시작 시 전체 데이터를 로딩할까?

임베딩 생성은 시간이 오래 걸립니다(건당 약 2초). 서버 시작 시 동기적으로 모든 임베딩을 생성하면 배포가 너무 오래 걸립니다. 따라서 서버는 빠르게 시작하고, 백그라운드에서 점진적으로 캐싱을 완료하는 전략을 선택했습니다.

**문제 상황**

```
Campaign 1,000개 * 임베딩 생성 2초 = 2,000초 (33분)
Blog 10,000개 * 임베딩 생성 2초 = 20,000초 (5.5시간)

→ 서버 시작이 너무 오래 걸림!
```

**결정**: **백그라운드 전체 로딩**

```mermaid
flowchart LR
    subgraph Phase1["Phase 1: 즉시 로딩 (1분 이내)"]
        A1[blog:exists:set 로딩]
    end

    subgraph Phase2["Phase 2: 백그라운드 (무제한)"]
        B1[전체 Campaign 캐싱]
        B2[전체 Blog 캐싱]
        B3[임베딩 큐 추가]
    end

    Phase1 --> Phase2
    
    Note1[서버는 바로 시작<br/>캐시 미스 시 DB 폴백]
```

> **📌 버전별 변경사항 (초기 로딩)**
> 
> |버전|범위|비고|
> |---|---|---|
> |v1|최근 100개 Campaign, 1000개 Blog|부분 캐싱|
> |**v2~v4**|전체 캐싱|Redis 8GB로 충분|

---

### 고민 4: 벡터 임베딩 생성을 동기? 비동기?

API 응답 속도와 사용자 경험을 위해 임베딩 생성은 비동기로 처리합니다. BullMQ를 사용하면 실패 시 자동 재시도도 가능하고, 서버 간 부하 분산도 됩니다.

**결정**: **BullMQ로 비동기 처리**

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant DB as MySQL
    participant R as Redis
    participant Q as BullMQ
    participant W as Worker

    U->>A: Campaign 생성 요청
    A->>DB: 저장
    A->>R: 기본 정보 캐싱
    A->>Q: 임베딩 큐 추가
    A->>U: 응답 (< 100ms)
    
    Note over Q,W: 비동기 처리
    Q->>W: 임베딩 생성 작업
    W->>W: 태그별 임베딩 생성 (2초)
    W->>R: embeddingTags 저장
```

**중복 방지 설정** - jobId를 명시하면 동일한 Campaign에 대한 중복 요청이 자동으로 제거됩니다.

```typescript
await this.embeddingQueue.add(
  'generate-campaign-embedding',
  { campaignId: campaign.id, tags: campaign.tags },
  {
    jobId: `campaign-embedding-${campaign.id}`, // 🔑 중복 방지
    removeOnComplete: true,
    removeOnFail: false,
    attempts: 3,
  }
);
```

> **📌 버전별 변경사항 (jobId)**
> 
> |버전|설정|문제점|
> |---|---|---|
> |v1|미언급|스케일 아웃 시 중복 큐 추가 가능|
> |**v2~v4**|`jobId` 명시 필수|중복 제거 보장 ✅|

---

### 고민 5: Redis → DB 동기화를 실시간? 주기적?

돈과 관련된 데이터(예산, 잔액)는 절대로 손실되면 안 됩니다. 처음에는 성능을 위해 Write-back(주기적 동기화)을 고려했지만, 서버 장애 시 데이터 손실 위험이 있어 실시간 동기화로 변경했습니다.

**데이터별 전략**

|데이터|동기화 방식|근거|
|---|---|---|
|**User.balance**|실시간 (DB 먼저)|돈, 무결성 최우선|
|**Campaign.dailySpent**|실시간 (DB 먼저)|예산 데이터 손실 방지|
|**Campaign 기본정보**|실시간 (DB 먼저)|변경 빈도 낮음|
|**Blog 기본정보**|실시간 (DB 먼저)|생성 후 거의 불변|

**결정**: **모든 중요 데이터 실시간 동기화**

> **📌 버전별 변경사항 (동기화 전략)**
> 
> |버전|`dailySpent` 전략|문제점|
> |---|---|---|
> |v1|Write-back (5초 지연)|서버 장애 시 데이터 손실 위험|
> |**v2~v4**|실시간 (DB 먼저)|무결성 보장 ✅|

---

### 고민 6: 삭제는 DB 먼저? Redis 먼저?

삭제된 캠페인이 비딩에 참여하면 안 됩니다. DB를 먼저 삭제하면 Redis 삭제 전까지 짧은 시간 동안 비딩에 참여할 수 있는 위험이 있습니다. 따라서 Redis를 먼저 삭제하여 즉시 비딩을 차단합니다.

```mermaid
flowchart LR
    subgraph Bad["❌ DB 먼저 삭제"]
        B1[10:00:00 DB soft delete] --> B2[10:00:01 비딩 요청]
        B2 --> B3[Redis는 아직 ACTIVE]
        B3 --> B4[삭제된 캠페인이 비딩 참여!]
    end

    subgraph Good["✅ Redis 먼저 삭제"]
        G1[10:00:00 Redis 삭제] --> G2[10:00:01 비딩 요청]
        G2 --> G3[Redis에 없음 → 스킵]
        G3 --> G4[즉시 비딩 차단됨]
    end
```

**결정**: **삭제는 Redis 먼저**

---

### 고민 7: 벡터 검색을 어디서 수행할까?

v3에서 RediSearch Vector DB를 도입했다가 v4에서 롤백했습니다. 현재 캠페인 규모(수백 개)에서는 애플리케이션 레벨 비교로 충분하고, RediSearch는 인프라 복잡도만 높였습니다. 필요해지면 언제든 재도입할 수 있습니다.

**결정**: **애플리케이션 레벨 태그별 비교**

> **📌 버전별 변경사항 (벡터 검색)**
> 
> |버전|방식|비고|
> |---|---|---|
> |v1~v2|애플리케이션 레벨 (단일 벡터)|N+1 문제, 구조 불일치|
> |v3|RediSearch FT.SEARCH|1회 쿼리, 10~30ms 목표|
> |**v4**|애플리케이션 레벨 (태그별 벡터)|인프라 단순화, 현재 규모 충분 ✅|
> 
> **v4 롤백 이유**:
> 
> - 캠페인 수백 개 수준 → RediSearch 오버엔지니어링
> - 실제 Matcher 로직은 태그별 비교 필요 → 단일 벡터 구조 불일치
> - 인프라 복잡도 증가 (RediSearch 모듈 필수)
> - 향후 캠페인 수천 개 이상 시 v3 재도입 고려

---

### 고민 8: 임베딩 구조를 어떻게 설계할까?

실제 Matcher 로직을 분석한 결과, 태그별로 유사도를 비교해야 했습니다. 단일 벡터 구조로는 이를 정확히 수행할 수 없어서, 태그별 임베딩 구조로 변경했습니다.

**결정**: **태그별 임베딩 구조**

```typescript
// v1~v3: 단일 벡터 (문제: Matcher와 구조 불일치)
embedding: number[]  // 전체 컨텐츠 임베딩

// v4: 태그별 벡터 (해결: Matcher 로직과 일치)
embeddingTags: {
  "React": [0.1, 0.2, ..., 0.384],
  "TypeScript": [0.3, 0.4, ..., 0.384],
  "Hooks": [0.5, 0.6, ..., 0.384]
}
```

> **📌 버전별 변경사항 (임베딩 구조)**
> 
> |버전|구조|문제점|
> |---|---|---|
> |v1~v3|`embedding: number[]` (단일 벡터)|Matcher는 태그별 비교 필요 → 구조 불일치|
> |**v4**|`embeddingTags: { [tag]: number[] }`|Matcher 로직과 일치 ✅|

---

### 고민 9: 블로그도 임베딩이 필요할까?

블로그 데이터를 분석한 결과, 유사도 비교에는 사용되지 않고 단순히 존재 확인(blogKey → blogId 조회)만 필요했습니다. 불필요한 임베딩 생성은 리소스 낭비이므로 과감히 제거했습니다.

**결정**: **블로그 임베딩 제거**

> **📌 버전별 변경사항 (블로그 임베딩)**
> 
> |버전|상태|비고|
> |---|---|---|
> |v1~v3|생성|리소스 낭비 (유사도 비교에 사용 안 함)|
> |**v4**|제거|blogKey → blogId 조회만 필요 ✅|

---

## 4. Redis 키 설계

### 4.1 Campaign 구조

Campaign은 비딩의 핵심 데이터입니다. 모든 정보를 하나의 JSON으로 통합하여 저장하며, 태그별 임베딩 벡터도 함께 포함됩니다. TTL은 60초로 설정하여 자동 갱신됩니다.

```json
campaign:{id}                 (JSON, TTL 60초)
{
  "id": "uuid",
  "userId": 123,
  "title": "광고 제목",
  "content": "광고 내용",
  "image": "https://cdn.example.com/ad.jpg",
  "url": "https://advertiser.com",
  "maxCpc": 5000,
  "dailyBudget": 100000,
  "totalBudget": 1000000,
  "isHighIntent": true,
  "status": "ACTIVE",
  "startDate": "2026-01-25T00:00:00.000Z",
  "endDate": "2026-02-25T00:00:00.000Z",
  "dailySpent": 50000,
  "totalSpent": 200000,
  "lastResetDate": "2026-01-25T00:00:00.000Z",
  "createdAt": "2026-01-20T10:00:00.000Z",
  "deletedAt": null,
  "tags": ["React", "TypeScript", "Hooks"],
  "embeddingTags": {
    "React": [0.1, 0.2, ..., 0.384],
    "TypeScript": [0.3, 0.4, ..., 0.384],
    "Hooks": [0.5, 0.6, ..., 0.384]
  }
}
```

**예산 홀드 (별도 관리)** - 경매 진행 중 예산을 일시적으로 확보합니다.

```
campaign:{id}:hold:total          (Integer)
campaign:{id}:hold:{auctionId}    (Integer, TTL 5분)
```

**동시성 제어** - 동시 수정을 방지합니다.

```
campaign:{id}:lock                (Lock, TTL 3초)
```

> **📌 버전별 변경사항 (Campaign 구조)**
> 
> |버전|구조|비고|
> |---|---|---|
> |v1~v2|분리된 Hash + String|`campaign:{id}:cache`, `campaign:{id}:embedding`, `campaign:{id}:spent_today`|
> |v3|통합 JSON + Vector Index|RediSearch 인덱스 필요|
> |**v4**|통합 JSON (Vector 제거)|`tags`, `embeddingTags` 추가, 인덱스 불필요 ✅|

### 4.2 Blog 구조

Blog는 비딩 요청 시 존재 확인 용도로 사용됩니다. 임베딩은 불필요하므로 제거했고, 빠른 존재 확인을 위해 Set 자료구조도 함께 사용합니다.

```json
blog:{id}                     (JSON, TTL 1시간)
{
  "id": 123,
  "userId": 456,
  "domain": "example.tistory.com",
  "name": "개발 블로그",
  "blogKey": "abc123",
  "verified": true,
  "createdAt": "2026-01-01T00:00:00.000Z"
}
```

**존재 확인용 Set** - O(1) 시간에 블로그 존재 여부를 확인할 수 있습니다.

```
blog:exists:set               (Set)
```

> **📌 버전별 변경사항 (Blog 구조)**
> 
> |버전|구조|비고|
> |---|---|---|
> |v1~v3|`embedding` 포함|불필요한 리소스 낭비|
> |**v4**|`embedding` 제거|존재 확인만 필요 ✅|

---

## 5. 캐싱 전략 (CUD)

### 5.1 Campaign CUD 전략

각 CUD 동작에 대해 상황별로 최적의 전략을 적용했습니다. Create는 트랜잭션 무결성, Update는 즉시 비딩 중단, Delete는 안전성과 환불까지의 로직을 최우선으로 고려했습니다.

|동작|전략|Redis 우선|이유|
|---|---|---|---|
|**Create**|DB First|❌|크레딧 차감 트랜잭션 무결성 우선|
|**Update**|Redis PAUSED → DB → Redis|⚠️ 부분|즉시 비딩 중단 + 정합성 보장|
|**Delete**|Redis First|✅|비딩 즉시 차단 (안전성 우선)|

#### 5.1.1 Create 흐름

Campaign 생성 시 크레딧 차감이 함께 이루어져야 합니다. 트랜잭션 무결성을 위해 DB 작업을 먼저 완료한 후 Redis에 캐싱합니다.

```mermaid
sequenceDiagram
    participant U as User
    participant S as CampaignService
    participant DB as MySQL
    participant R as Redis
    participant Q as EmbeddingQueue

    U->>S: createCampaign()
    
    rect rgb(255, 240, 240)
        Note over S,DB: 트랜잭션
        S->>DB: 크레딧 차감
        S->>DB: 캠페인 저장
    end
    
    S->>R: saveCampaignCacheById()
    S->>Q: add('generate-campaign-embedding')
    S->>U: 응답 반환
```

#### 5.1.2 Update 흐름

Update 시에는 먼저 Redis 상태를 PAUSED로 변경하여 비딩을 즉시 중단합니다. 이후 DB 업데이트가 완료되면 Redis를 최종 동기화합니다. 실패 시에는 보상 트랜잭션으로 상태를 복원합니다.

```mermaid
sequenceDiagram
    participant U as User
    participant S as CampaignService
    participant R as Redis
    participant DB as MySQL
    participant Q as EmbeddingQueue

    U->>S: updateCampaign()
    
    rect rgb(255, 255, 200)
        Note over S,R: 1. 즉시 비딩 중단
        S->>R: updateCampaignStatus(PAUSED)
        Note right of R: embeddingTags 보존!
    end
    
    rect rgb(240, 255, 240)
        Note over S,DB: 2. DB 업데이트
        S->>DB: update()
    end
    
    alt 성공
        S->>R: saveCampaignCacheById()
        opt 태그 변경 시
            S->>Q: add('generate-campaign-embedding')
        end
        S->>U: 응답 반환
    else 실패
        rect rgb(255, 200, 200)
            Note over S,R: 보상 트랜잭션
            S->>R: updateCampaignStatus(원래 상태)
        end
        S->>U: 에러 반환
    end
```

**핵심**: `updateCampaignStatus`는 `JSON.SET $.status`로 상태만 변경하여 **embeddingTags를 보존**합니다.

#### 5.1.3 Delete 흐름

삭제 시에는 비딩 즉시 차단이 최우선입니다. 캠페인 삭제는 **RTB 비딩 즉시 차단 → 소유권 검증 → Redis 완전 삭제 → DB Soft Delete + 예산 환불**의 4단계로 진행됩니다.

```mermaid
sequenceDiagram
    participant U as User
    participant S as CampaignService
    participant R as Redis
    participant DB as MySQL

    U->>S: deleteCampaign(campaignId, userId)
    
    rect rgb(255, 250, 240)
        Note over S,R: 0. 캠페인 조회 및 검증
        S->>R: findCampaignCacheById()
        R-->>S: cachedCampaign
        alt 캠페인 없음
            S->>U: NotFoundException
        end
    end
    
    rect rgb(255, 240, 240)
        Note over S,R: 1. 비딩 즉시 차단 (임시 PAUSED)
        S->>R: updateCampaignStatus(PAUSED)
        Note right of R: RTB 비딩 일시 중단<br/>(소유권 검증 전)
    end
    
    rect rgb(255, 245, 245)
        Note over S: 2. 소유권 검증
        alt userId 불일치
            S->>R: updateCampaignStatus(ACTIVE)
            S->>U: ForbiddenException
        end
    end
    
    rect rgb(255, 235, 235)
        Note over S,R: 3. Redis 완전 삭제
        S->>R: deleteCampaignCacheById()
        Note right of R: 캠페인 데이터 + 임베딩<br/>완전 제거 (RTB 완전 차단)
    end
    
    rect rgb(240, 240, 255)
        Note over S,DB: 4. DB Soft Delete + 예산 환불 (트랜잭션)
        S->>DB: BEGIN TRANSACTION
        S->>DB: delete(campaignId) - Soft Delete
        
        alt totalBudget 설정됨 && 남은 예산 > 0
            Note over S,DB: 4-1. 남은 예산 계산
            Note right of S: remainingBudget =<br/>totalBudget - totalSpent
            
            S->>DB: SELECT user (pessimistic_write lock)
            DB-->>S: user
            
            alt 사용자 없음
                S->>DB: ROLLBACK
                S->>U: NotFoundException
            end
            
            Note over S,DB: 4-2. 잔액 환불
            S->>DB: UPDATE user.balance<br/>(+remainingBudget)
            
            Note over S,DB: 4-3. 크레딧 히스토리 기록
            S->>DB: INSERT CreditHistory<br/>(CHARGE, remainingBudget)
        end
        
        S->>DB: COMMIT
    end
    
    S->>U: 응답 반환 (void)
```

캠페인의 존재 여부 확인 후부터는 비딩 차단을 위해 Paused를 걸고 작업을 진행하게 됩니다.
이후에 Redis 완전 삭제 후, DB의 Soft Delete와 예산 환불은 하나의 트랜젝션으로 묶여서 진행됩니다.

### 5.2 Cron Job 동기화

정기적으로 실행되는 Cron Job에서도 DB와 Redis의 정합성을 유지해야 합니다. 상태 변경과 예산 리셋 모두 DB를 먼저 업데이트한 후 Redis를 동기화합니다.

```mermaid
flowchart TB
    subgraph StatusUpdate["상태 업데이트 (매 분)"]
        S1[DB: PENDING → ACTIVE] --> S2[Redis 동기화]
        S3[DB: ACTIVE → ENDED] --> S4[Redis 동기화]
    end

    subgraph BudgetReset["예산 리셋 (매일 자정)"]
        B1[DB: dailySpent = 0] --> B2[전체 Campaign 조회]
        B2 --> B3[Redis: dailySpent = 0]
    end
```

### 5.3 Blog Create 전략

Blog 생성은 단순하게 DB First 전략을 사용합니다. 생성 후 Redis에 캐싱하고, exists set에도 자동으로 추가됩니다.

```mermaid
sequenceDiagram
    participant S as BlogService
    participant DB as MySQL
    participant R as Redis

    S->>DB: createBlog()
    S->>DB: findById()
    S->>R: saveBlogCacheById()
    Note right of R: blog:exists:set에도 자동 추가
```

---

## 6. 코드 가이드라인

### 6.1 Event-Based 초기화

서버 시작 시 ML 모델 로딩 → 캐싱 → 임베딩 생성 순서를 보장하기 위한 구현입니다. EventEmitter를 전역으로 한 번만 등록하고, 각 서비스에서 이벤트를 수신합니다.

#### Step 1: EventEmitterModule 추가

```typescript
// app.module.ts
@Module({
  imports: [
    EventEmitterModule.forRoot(), // 전역 등록 (1회만)
    // ...
  ],
})
export class AppModule {}
```

#### Step 2: XenovaMLEngine 이벤트 발행

```typescript
// xenova-mlEngine.ts
@Injectable()
export class XenovaMLEngine implements OnApplicationBootstrap {
  private modelReady = false;

  constructor(private readonly eventEmitter: EventEmitter2) {}

  async onApplicationBootstrap() {
    await this.loadModel();
    this.modelReady = true;
    this.eventEmitter.emit('ml.model.ready');
    this.logger.log('✅ ML Model ready, event emitted');
  }
}
```

#### Step 3: Service 이벤트 수신

```typescript
// campaign.service.ts
@Injectable()
export class CampaignService {
  @OnEvent('ml.model.ready')
  onModelReady(): void {
    this.loadAllCampaigns().catch((error) => {
      this.logger.error('Campaign 초기 로딩 실패:', error);
    });
  }

  private async loadAllCampaigns(): Promise<void> {
    const campaigns = await this.campaignRepository.findAllActive();

    for (const campaign of campaigns) {
      await this.campaignCacheRepository.saveCampaignCacheById(
        campaign.id,
        this.convertToCachedCampaignType(campaign)
      );

      await this.embeddingQueue.add(
        'generate-campaign-embedding',
        { campaignId: campaign.id, tags: campaign.tags },
        { jobId: `campaign-embedding-${campaign.id}` }
      );

      await new Promise((resolve) => setTimeout(resolve, 10)); // 부하 분산
    }

    this.logger.log(`✅ Loaded ${campaigns.length} campaigns`);
  }
}
```

### 6.2 태그별 임베딩 생성

EmbeddingWorker는 각 태그에 대해 개별적으로 임베딩을 생성하여 저장합니다. 이 구조 덕분에 Matcher에서 태그별 정밀 유사도 비교가 가능합니다.

#### CachedCampaign 타입 정의

```typescript
// campaign.types.ts
export type CachedCampaign = {
  id: string;
  userId: number;
  title: string;
  content: string;
  // ... 기타 필드
  tags?: string[];
  embeddingTags?: { [tagName: string]: number[] };
};
```

#### Repository 핵심 메서드

```typescript
// redis-campaign.cache.repository.ts

// 상태만 업데이트 (embeddingTags 보존)
async updateCampaignStatus(id: string, status: CampaignStatus): Promise<void> {
  await this.redis.call(
    'JSON.SET',
    `campaign:${id}`,
    '$.status',
    JSON.stringify(status)
  );
}

// 태그별 임베딩 업데이트
async updateCampaignEmbeddingTags(
  id: string,
  embeddingTags: { [tagName: string]: number[] }
): Promise<void> {
  await this.redis.call(
    'JSON.SET',
    `campaign:${id}`,
    '$.embeddingTags',
    JSON.stringify(embeddingTags)
  );
}
```

#### EmbeddingWorker 구현

```typescript
// embedding.worker.ts
@Processor('embedding-queue')
export class EmbeddingWorker extends WorkerHost {
  async process(job: Job): Promise<void> {
    if (job.name === 'generate-campaign-embedding') {
      const { campaignId, tags } = job.data;
      await this.generateCampaignEmbedding(campaignId, tags);
    }
  }

  private async generateCampaignEmbedding(
    campaignId: string,
    tags?: string[]
  ): Promise<void> {
    // 태그 정보 확인
    let targetTags = tags;
    
    if (!targetTags) {
      const campaign = await this.campaignCacheRepository.findCampaignCacheById(campaignId);
      if (!campaign?.tags || campaign.tags.length === 0) {
        this.logger.warn(`Campaign ${campaignId} has no tags, skipping`);
        return;
      }
      targetTags = campaign.tags;
    }

    // 각 태그별로 임베딩 생성
    const embeddingTags: { [tagName: string]: number[] } = {};

    for (const tagName of targetTags) {
      const embedding = await this.mlEngine.getEmbedding(tagName);
      embeddingTags[tagName] = embedding;
    }

    // Redis에 저장
    await this.campaignCacheRepository.updateCampaignEmbeddingTags(
      campaignId,
      embeddingTags
    );

    this.logger.log(`✅ Generated embeddings for campaign ${campaignId}`);
  }
}
```

### 6.3 비딩 로직 (TransformerMatcher)

비딩 시 요청 태그와 캠페인 태그 간의 유사도를 계산합니다. 각 태그별 임베딩을 비교하여 가장 높은 유사도를 기준으로 후보를 선정합니다.

```mermaid
flowchart TD
    A[비딩 요청 태그] --> B[모든 ACTIVE 캠페인 조회]
    B --> C{embeddingTags 있음?}
    C -->|없음| D[스킵]
    C -->|있음| E{예산 여유 있음?}
    E -->|없음| D
    E -->|있음| F[태그별 유사도 계산]
    F --> G{maxSimilarity >= 0.4?}
    G -->|아니오| D
    G -->|예| H[후보 목록에 추가]
    H --> I[유사도 기준 정렬]
    I --> J[경매 진행]
```

```typescript
@Injectable()
export class TransformerMatcher implements Matcher {
  async findCandidatesByTags(context: DecisionContext): Promise<Candidate[]> {
    const campaigns = await this.getAllActiveCampaigns();
    const candidates: Candidate[] = [];

    for (const campaign of campaigns) {
      // 임베딩 없으면 스킵
      if (!campaign.embeddingTags) continue;
      
      // 예산 체크
      if (campaign.dailySpent >= campaign.dailyBudget) continue;

      // 요청 태그와 캠페인 태그 비교
      let maxSimilarity = 0;

      for (const requestTag of context.tags) {
        const requestEmbedding = await this.mlEngine.getEmbedding(requestTag);

        for (const [, campaignEmbedding] of Object.entries(campaign.embeddingTags)) {
          const similarity = this.cosineSimilarity(requestEmbedding, campaignEmbedding);
          maxSimilarity = Math.max(maxSimilarity, similarity);
        }
      }

      if (maxSimilarity >= 0.4) {
        candidates.push({ campaign, similarity: maxSimilarity });
      }
    }

    return candidates.sort((a, b) => b.similarity - a.similarity);
  }
}
```

---

## 7. 주의사항 및 체크리스트

### 7.1 반드시 지킬 것

다음 규칙들은 시스템 안정성과 데이터 정합성을 위해 반드시 준수해야 합니다.

```
✅ image 바이너리는 절대 캐싱하지 않음 (용량 큼)
✅ image URL은 캐싱함
✅ 삭제는 Redis 먼저 → DB 나중에
✅ 생성/수정은 DB 먼저 → Redis 나중에
✅ dailySpent는 DB 먼저 → Redis 나중에
✅ TTL 설정 (campaign 60초, blog 1시간)
✅ 캐시 미스 시 DB 폴백 구현
✅ deleted_at IS NULL 조건 항상 포함
✅ BullMQ jobId 명시적 설정
✅ 임베딩 없는 Campaign 비딩 스킵
✅ EventEmitter 전역 등록 1회만
✅ updateCampaignStatus로 embeddingTags 보존
```

### 7.2 성능 고려사항

캐싱 성능을 최적화하기 위한 가이드라인입니다.

```
✅ JSON.GET/SET 사용 (통합 구조)
✅ 벡터 임베딩은 반드시 비동기 (BullMQ)
✅ 대량 데이터 로딩 시 부하 분산 (10ms sleep)
✅ 태그별 임베딩으로 정확한 유사도 비교
✅ 애플리케이션 레벨 비교 (캠페인 수백 개 충분)
```

### 7.3 테스트 항목

배포 전 반드시 확인해야 할 테스트 항목들입니다.

```
✅ Event-Based 초기화 순서 확인
✅ Campaign JSON 저장/조회 확인
✅ 태그별 임베딩 생성 확인
✅ embeddingTags 보존 확인 (Update 시)
✅ 보상 트랜잭션 동작 확인
✅ 비딩 응답 시간 측정 (목표: <100ms)
✅ 임베딩 큐 중복 방지 확인
✅ 임베딩 없으면 비딩 스킵 확인
✅ Cron Job Redis 동기화 확인
```

---

## 8. 예상 이슈 및 해결책

### 이슈 1: 임베딩 생성 실패

임베딩 생성 실패 시 해당 캠페인은 비딩에 참여할 수 없습니다. BullMQ의 재시도 메커니즘과 모니터링으로 대응합니다.

```mermaid
flowchart LR
    A[Campaign 생성] --> B[큐에 추가]
    B --> C{Worker 성공?}
    C -->|실패| D[재시도 3회]
    D -->|계속 실패| E[Dead Letter Queue]
    E --> F[모니터링 알림]
    C -->|성공| G[비딩 참여 가능]
    
    H[배치 작업<br/>1일 1회] --> I[누락 임베딩 재생성]
```

---

### 이슈 2: Redis 메모리 부족

현재 8GB 메모리에 예상 사용량 ~500MB로 여유가 있지만, 데이터 증가에 대비한 모니터링이 필요합니다.

**해결책**

```
1. TTL 설정으로 자동 정리 (campaign: 60초, blog: 1시간)
2. LRU 정책 설정 (maxmemory-policy: allkeys-lru)
3. 메모리 사용률 80% 이상 시 알림
```

---

### 이슈 3: DB-Redis 불일치

Update 실패 시 Redis만 PAUSED 상태로 남을 수 있습니다. 보상 트랜잭션과 정기 검증으로 대응합니다.

**해결책**

```
1. Update 시 Redis PAUSED 먼저 → 비딩 차단
2. 실패 시 보상 트랜잭션 (상태 복원)
3. 정합성 검증 배치 (24시간마다)
4. 불일치 발견 시 알림 + 자동 재캐싱
```

---

### 이슈 4: 초기화 순서 문제

v4에서 Event-Based 초기화로 해결했습니다. 모델 로딩 완료 후에만 캐싱이 시작됩니다.

**해결책 (v4)**

```
EventEmitter2 사용
├── XenovaMLEngine → 'ml.model.ready' 이벤트 발행
└── Services → @OnEvent('ml.model.ready') 수신
```

---

### 이슈 5: Update 시 embeddingTags 손실

전체 덮어쓰기 대신 `updateCampaignStatus` 메서드로 상태만 변경하여 임베딩을 보존합니다.

**해결책 (v4)**

```
updateCampaignStatus 메서드 사용
├── JSON.SET $.status로 상태만 변경
└── embeddingTags 보존됨
```

---

## 9. 최종 구현 상태 요약

### 9.1 Campaign 캐싱 ✅ 완료

모든 Campaign CRUD 동작에 대한 캐싱 전략이 구현되었습니다.

|기능|구현 상태|전략|비고|
|---|---|---|---|
|Create|✅|DB First|크레딧 차감 트랜잭션|
|Update|✅|Redis PAUSED → DB → Redis|embeddingTags 보존|
|Delete|✅|Redis First|비딩 즉시 차단|
|Cron 상태|✅|DB First → Redis|정합성 보장|
|Cron 예산|✅|DB First → Redis|정합성 보장|
|초기 로딩|✅|Event-Based|태그별 임베딩|

### 9.2 Blog 캐싱 ✅ 완료

Blog는 존재 확인 용도로만 사용되므로 단순한 캐싱 전략을 적용했습니다.

|기능|구현 상태|전략|비고|
|---|---|---|---|
|Create|✅|DB First|exists set 자동 추가|
|초기 로딩|✅|Event-Based|임베딩 제거|

### 9.3 성능 및 정합성

캐시 히트율과 데이터 정합성 현황입니다.

**캐시 히트율**:

- Campaign 초기 로딩: 100% (전체 캐싱)
- Blog 초기 로딩: 100% (전체 캐싱)
- RTB 비딩: 예상 99%+ (TTL 60초)

**데이터 정합성**:

|항목|DB → Redis|Redis → DB|보장 방법|
|---|---|---|---|
|Campaign Create|✅|❌|DB First|
|Campaign Update|✅|❌|DB → Redis 동기화|
|Campaign Delete|⚠️|✅|Redis First (Soft Delete + refund transaction)|
|Cron 상태|✅|❌|DB → Redis 동기화|
|Cron 예산|✅|❌|DB → Redis 동기화|
|Blog Create|✅|❌|DB First|
|비딩 예산|✅|❌|DB First → Redis|

---

## 11. 확장성 고려

### 현재 규모 (캠페인 수백 개)

현재 규모에서는 v4 Final 아키텍처가 최적입니다. 단순하고 안정적이며, 디버깅과 유지보수가 쉽습니다.

- ✅ v4 Final이 최적 (단순하고 안정적)
- ✅ 애플리케이션 레벨 태그별 비교 충분
- ✅ Redis 8GB 메모리 여유 충분

### 향후 규모 (캠페인 수천 개 이상)

데이터가 크게 증가하면 v3의 RediSearch Vector DB 재도입을 검토할 수 있습니다.

- ⚠️ Redis Vector Search 재도입 고려 (v3 방식)
- ⚠️ FT.SEARCH 하이브리드 쿼리 활용
- ⚠️ HNSW 파라미터 튜닝 필요

### 전환 시점 기준

다음 조건 중 하나라도 충족되면 아키텍처 재검토가 필요합니다.

```
1. Redis 메모리 사용률 70% 이상
2. Campaign 수 10,000개 이상
3. 비딩 응답 시간 100ms 초과
4. 캐시 적중률 모니터링 결과 기반
```

---

## 12. 참고 자료

- Redis JSON 문서: https://redis.io/docs/stack/json/
- BullMQ 문서: https://docs.bullmq.io/
- NestJS Event Emitter: https://docs.nestjs.com/techniques/events
- all-MiniLM-L6-v2: https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
- ioredis 문서: https://github.com/redis/ioredis

---

---

# 📜 아키텍처 변천사

이 섹션은 v1부터 v4 Final까지의 의사결정 과정과 교훈을 기록합니다. 왜 이런 설계가 되었는지 맥락을 이해하는 데 도움이 됩니다.

## 버전별 핵심 변화 타임라인

```mermaid
timeline
    title BoostAD 캐싱 아키텍처 진화
    
    2025-01-19 : v1 기초 설계
               : Hash 분리 구조
               : Write-back 동기화
               
    2025-01-25 : v2 안정성 강화
               : 실시간 동기화
               : 전체 캐싱 전략
               
    2025-01-25 : v3 성능 극대화 시도
               : RediSearch Vector DB
               : 통합 JSON 구조
               
    2026-01-29 : v4 현실적 재조정
               : Event-Based 초기화
               : 태그별 임베딩
               : Vector DB 제거
               
    2026-01-29 : v4 Final 완전한 구현
               : CUD 전략 완성
               : Cron 동기화
```

---

## 핵심 의사결정 변화 추적

### 1. 데이터 동기화 전략의 진화

처음에는 성능을 위해 Write-back(5초 지연)을 선택했지만, 서버 장애 시 예산 데이터 손실 위험을 인식하고 실시간 동기화로 변경했습니다. **돈과 관련된 데이터는 절대 손실되면 안 됩니다.**

```mermaid
flowchart TD
    subgraph V1["v1: Write-back (5초 지연)"]
        A1[Redis 먼저 업데이트] --> A2[5초마다 DB 동기화]
        A2 --> A3[❌ 서버 장애 시 데이터 손실 위험]
    end

    subgraph V2["v2~v4: 실시간 동기화"]
        B1[DB 먼저 업데이트] --> B2[Redis 캐시 갱신]
        B2 --> B3[✅ 무결성 보장]
    end

    V1 -->|문제 인식| V2
```

**💡 교훈**: 5초 지연의 리스크를 정확히 인식. RTB에서 예산 데이터 손실은 비즈니스 치명적 → 성능보다 정합성 선택

---

### 2. Redis 데이터 구조의 변천

분리된 Hash 구조에서 통합 JSON으로 변경하여 N+1 문제를 해결했습니다. v3에서 RediSearch를 도입했다가 v4에서 제거한 것은 현재 규모에 맞는 적정 기술을 선택한 결과입니다.

```mermaid
flowchart LR
    subgraph V1V2["v1~v2: Hash 기반 분리 키"]
        A1["campaign:{id}:cache"]
        A2["campaign:{id}:embedding"]
        A3["campaign:{id}:spent_today"]
        A1 --> P1[N+1 조회 문제]
    end

    subgraph V3["v3: 통합 JSON + Vector Search"]
        B1["campaign:{id} (JSON)"]
        B1 --> P2[1회 쿼리 완료]
        P2 --> P3[❌ 인프라 복잡도]
        P3 --> P4[❌ 구조 불일치]
    end

    subgraph V4["v4: 통합 JSON (Vector 제거)"]
        C1["campaign:{id} (JSON)"]
        C2["embeddingTags: { tag: [...] }"]
        C1 --> C2
        C2 --> P5[✅ 인프라 단순화]
        P5 --> P6[✅ Matcher와 구조 일치]
    end

    V1V2 --> V3
    V3 -->|현실적 재조정| V4
```

**💡 교훈**: v3에서 "더 좋은 기술"을 도입했다가, v4에서 "현재 규모에 적합한 기술"로 롤백. 오버엔지니어링 인식 능력이 중요.

---

### 3. 벡터 검색 방식의 U턴

v3에서 RediSearch를 도입하여 성능을 대폭 개선하려 했지만, 현재 캠페인 규모(수백 개)에서는 오버엔지니어링이었습니다. 또한 실제 Matcher 로직이 태그별 비교를 필요로 했기 때문에 단일 벡터 구조와 맞지 않았습니다.

```mermaid
flowchart TD
    subgraph V1V2["v1~v2: App 레벨 (단일 벡터)"]
        A[애플리케이션에서 코사인 유사도 계산]
        A --> AP[단순하지만 N+1 문제]
    end

    subgraph V3["v3: RediSearch FT.SEARCH"]
        B[Redis 내부에서 벡터 검색]
        B --> BP1[1회 하이브리드 쿼리]
        B --> BP2[10~30ms 목표]
        BP1 --> BX1[❌ 캠페인 수백 개에 오버엔지니어링]
        BP2 --> BX2[❌ 태그별 비교 불가]
    end

    subgraph V4["v4: App 레벨 (태그별 벡터)"]
        C[애플리케이션에서 태그별 비교]
        C --> CP1[✅ 인프라 단순화]
        C --> CP2[✅ Matcher 로직과 일치]
        CP1 --> CF[향후 확장 시 v3 재도입 가능]
    end

    V1V2 -->|성능 개선 욕구| V3
    V3 -->|현실적 재평가| V4
```

**💡 교훈**: "최신 기술 = 최선"이 아님. 현재 규모와 실제 비즈니스 로직에 맞는 선택이 중요.

---

### 4. 초기화 순서 문제 해결

v1~v3에서는 OnModuleInit으로 초기화했는데, NestJS 모듈 초기화 순서가 보장되지 않아 모델 로딩 전에 임베딩을 요청하는 버그가 있었습니다. v4에서 Event-Based로 변경하여 명시적으로 순서를 보장합니다.

```mermaid
flowchart TD
    subgraph V1V3["v1~v3: OnModuleInit"]
        A[NestJS 모듈 초기화] --> B{순서 보장?}
        B -->|❌ 보장 안 됨| C[모델 로딩 전 임베딩 시도]
        C --> D[실패!]
    end

    subgraph V4["v4: Event-Based"]
        E[XenovaMLEngine.onApplicationBootstrap]
        E --> F[모델 로딩 완료]
        F --> G["emit('ml.model.ready')"]
        G --> H["@OnEvent('ml.model.ready')"]
        H --> I[캐싱 시작]
        I --> J[✅ 순서 보장!]
    end

    V1V3 -->|핵심 버그 발견| V4
```

**💡 교훈**: 암묵적 순서 의존 → 명시적 계약으로 전환. EventEmitter로 의존성 순서를 명확히.

---

### 5. 임베딩 구조의 정교화

실제 Matcher 로직을 분석한 결과, 태그별 유사도 비교가 필요했습니다. 단일 벡터 구조로는 이를 정확히 수행할 수 없어서 태그별 임베딩 구조로 변경했습니다.

```mermaid
flowchart LR
    subgraph V1V3["v1~v3: 단일 벡터"]
        A["embedding: [0.1, 0.2, ...]"]
        A --> B[전체 컨텐츠 임베딩]
        B --> C[❌ Matcher는 태그별 비교 필요]
    end

    subgraph V4["v4: 태그별 벡터"]
        D["embeddingTags: {<br/>React: [...],<br/>TypeScript: [...],<br/>Hooks: [...]<br/>}"]
        D --> E[✅ Matcher 로직과 일치]
        E --> F[✅ 태그별 정밀 유사도 비교]
    end

    V1V3 --> V4
```

**💡 교훈**: 기술 구현이 아닌 비즈니스 요구사항(Matcher 로직)에서 데이터 구조를 도출.

---

### 6. 블로그 임베딩의 과감한 제거

블로그 데이터를 분석한 결과, 임베딩은 사용되지 않고 단순히 존재 확인만 필요했습니다. 불필요한 임베딩 생성은 리소스 낭비이므로 과감히 제거했습니다.

```mermaid
flowchart LR
    subgraph V1V3["v1~v3"]
        A[Blog 생성] --> B[임베딩 생성 2초]
        B --> C[Redis 저장]
        C --> D[❌ 유사도 비교에 사용 안 함]
    end

    subgraph V4["v4"]
        E[Blog 생성] --> F[기본 정보만 저장]
        F --> G[blog:exists:set 추가]
        G --> H[✅ 리소스 절약]
    end

    V1V3 -->|"실제로 필요한가?"| V4
```

**💡 교훈**: "있으니까 쓰자"가 아닌 "실제로 필요한가?" 질문. 불필요한 복잡도 제거.

---

### 7. CUD 전략의 완성 (v4 Final)

모든 CUD 동작을 동일 전략으로 처리하지 않고, 각 상황의 우선순위를 분석하여 차별화했습니다.

```mermaid
flowchart TD
    subgraph Create["Create: DB First"]
        C1[크레딧 차감 트랜잭션 무결성 우선]
        C1 --> C2[트랜잭션 완료 → Redis 캐싱]
    end

    subgraph Update["Update: 하이브리드"]
        U1[즉시 비딩 중단 + 정합성 보장]
        U1 --> U2[Redis PAUSED → DB → Redis]
        U2 --> U3[embeddingTags 보존]
        U3 --> U4[실패 시 보상 트랜잭션]
    end

    subgraph Delete["Delete: Redis First"]
        D1[비딩 즉시 차단 최우선]
        D1 --> D2[Redis 삭제]
        D2 --> D3[DB Soft Delete + 예산 환불 트랜젝션]
    end
```

**💡 교훈**: 상황별 최적 전략 차별화. 트랜잭션 무결성, 비딩 차단 속도 등 각 상황의 우선순위를 분석.

---

## 아키텍처 성숙도 곡선

프로젝트가 진행되면서 복잡도가 한 번 증가했다가 현실적인 수준으로 조정되는 패턴을 보여줍니다. 이는 건강한 아키텍처 진화 과정입니다.

```mermaid
graph LR
    subgraph Curve["복잡도 변화"]
        V1[v1<br/>기초] --> V2[v2<br/>안정화]
        V2 --> V3[v3<br/>성능 극대화 시도]
        V3 --> V4[v4 Final<br/>현실적 재조정]
    end

    style V1 fill:#90EE90
    style V2 fill:#98FB98
    style V3 fill:#FFB6C1
    style V4 fill:#90EE90
```

**패턴**: 초기 단순 → 성능 욕심으로 복잡도 증가 → 현실 인식 후 적정 수준으로 조정

---

## 최종 아키텍처의 5가지 강점

|#|강점|설명|
|---|---|---|
|1|**안정성**|Event-Based 초기화로 순서 보장, 보상 트랜잭션으로 실패 복구|
|2|**정확성**|태그별 임베딩으로 Matcher 로직과 일치, embeddingTags 보존 메커니즘|
|3|**효율성**|블로그 임베딩 제거로 리소스 절약, Vector DB 제거로 인프라 단순화|
|4|**단순성**|Redis Stack만으로 충분, 디버깅/테스트 용이한 구조|
|5|**확장성**|현재 규모 최적, 필요 시 v3 Vector Search 재도입 가능|

---

## 6가지 핵심 교훈

|#|교훈|적용 사례|
|---|---|---|
|1|**"더 좋은 기술"보다 "적합한 기술"**|v3→v4 RediSearch 롤백|
|2|**암묵적 순서 의존 → 명시적 계약**|Event-Based 초기화 전환|
|3|**비즈니스 로직에서 데이터 구조 도출**|태그별 임베딩 구조|
|4|**"있으니까 쓰자" → "실제로 필요한가?"**|블로그 임베딩 제거|
|5|**상황별 최적 전략 차별화**|CUD별 다른 전략|
|6|**데이터 무결성 > 성능**|Write-back 폐기 결정|

---

## 버전별 주요 변경 비교표

| 항목                   | v1           | v2           | v3                 | v4 Final             |
| ---------------------- | ------------ | ------------ | ------------------ | -------------------- |
| **초기화 방식**        | OnModuleInit | OnModuleInit | OnModuleInit       | Event-Based ✅       |
| **데이터 구조**        | Hash 분리    | Hash 분리    | 통합 JSON          | 통합 JSON ✅         |
| **벡터 검색**          | App 레벨     | App 레벨     | RediSearch         | App 레벨 (태그별) ✅ |
| **임베딩 구조**        | 단일 벡터    | 단일 벡터    | 단일 벡터          | 태그별 벡터 ✅       |
| **블로그 임베딩**      | 생성         | 생성         | 생성               | 제거 ✅              |
| **dailySpent 동기화**  | Write-back   | 실시간       | 실시간             | 실시간 ✅            |
| **Campaign 캐싱 범위** | 최근 100개   | 전체         | 전체               | 전체 ✅              |
| **jobId 설정**         | 미언급       | 명시 필수    | 명시 필수          | 명시 필수 ✅         |
| **CUD 전략**           | 미정의       | 부분 정의    | 부분 정의          | 완전 정의 ✅         |
| **Cron 동기화**        | 미구현       | 미구현       | 미구현             | 구현 완료 ✅         |
| **인프라 요구사항**    | Redis        | Redis        | Redis + RediSearch | Redis ✅             |
