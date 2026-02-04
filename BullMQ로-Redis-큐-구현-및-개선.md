## 1) BullMQ가 해결하는 문제

임베딩 생성처럼 시간이 걸리거나 실패/재시도가 필요한 작업을 요청 흐름에서 바로 처리하면:

- 응답 시간이 길어지고
- 서버 재시작/장애 시 작업이 유실되고
- 작업 실패 시 재시도/관측이 어렵다.

BullMQ는 작업을 **Redis에 job으로 적재**하고, 별도의 컨슈머가 **꺼내서 처리**하게 해서 위 문제를 줄일 수 있다.

---

## 2) 전체 아키텍처

```
CampaignService (Producer)
  └─ queue.add("generate-campaign-embedding", { campaignId })
        ↓
Redis (BullMQ job storage)
        ↓
EmbeddingWorker (Consumer / WorkerHost)
  └─ process(job) 실행
        ↓
campaign:{id} JSON 문서에 embeddingTags 업데이트(JSON.SET)
```

- **Producer**: 작업을 “넣는” 코드 (`Queue.add`)
- **Queue/Redis**: 작업이 저장되는 곳
- **Consumer(Worker)**: 작업을 “꺼내 처리하는” 코드 (`@Processor` + `WorkerHost.process`)

---

## 3) (설정) QueueModule에서 Redis 연결 + 큐 등록

### 3-1. Redis 연결 설정 (`BullModule.forRootAsync`)

파일: `web27-boostcamp/backend/src/queue/queue.module.ts`

```ts
BullModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (configService: ConfigService) => ({
    connection: {
      host: configService.get('REDIS_HOST', 'localhost'),
      port: configService.get('REDIS_PORT', 16379),
    },
  }),
  inject: [ConfigService],
})
```

- BullMQ는 내부적으로 Redis를 사용해서 job 상태/데이터를 저장
- 이 프로젝트에서는 `REDIS_HOST`, `REDIS_PORT` 환경변수로 연결을 구성

### 3-2. 큐 이름 등록 (`BullModule.registerQueue`)

```ts
BullModule.registerQueue({
  name: 'embedding-queue',
})
```

- 큐 이름은 Producer/Consumer가 **같은 문자열**을 공유해야 함
  - Producer: `@InjectQueue('embedding-queue')`
  - Consumer: `@Processor('embedding-queue')`

### 3-3. Worker 등록(Provider)

```ts
providers: [EmbeddingWorker],
```

> 주의: `QueueModule`을 `AppModule`이 import하고 있으면, **API 서버 프로세스가 뜰 때 워커도 같이 뜸.**
> (운영에서 “워커 분리 배포”를 하고 싶다면 별도의 worker-only 앱/프로세스로 분리해야함)

---

## 4) (Producer) CampaignService가 Job을 큐에 넣는 흐름

### 4-1. Queue 인스턴스 주입 (`@InjectQueue`)

파일: `web27-boostcamp/backend/src/campaign/campaign.service.ts`

```ts
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import type { EmbeddingJobData } from 'src/queue/types/queue.type';

constructor(
  @InjectQueue('embedding-queue')
  private readonly embeddingQueue: Queue<EmbeddingJobData>,
) {}
```

- `@InjectQueue('embedding-queue')`는 Nest DI가 해당 큐의 `Queue` 객체를 주입해줌
- 그래서 `this.embeddingQueue.add(...)`를 호출할 수 있다.
- (주의) Queue객체를 주입하려는 컨텍스트에 Redis 큐를 생성하는 모듈이 존재해야함

### 4-2. 어떤 타이밍에 job을 넣나?

ML 모델이 준비되면 캠페인 전체를 Redis에 적재하고, 임베딩 생성을 job으로 큐잉함

```ts
@OnEvent('ml.model.ready')
onModelReady(): void {
  this.loadAllCampaigns().catch((error) => {
    this.logger.error('Campaign 초기 로딩 실패:', error);
  });
}
```

이 이벤트(`ml.model.ready`)는 `XenovaMLEngine`이 부트스트랩 시 모델 로딩을 끝낸 뒤 emit
### 4-3. job 추가(`Queue.add`) + 옵션

```ts
await this.embeddingQueue.add(
  'generate-campaign-embedding',
  { campaignId: campaign.id },
  {
    jobId: `campaign-embedding-${campaign.id}`,
    removeOnComplete: true,
    removeOnFail: false,
    attempts: 3,
  }
);
```

- `name`: `'generate-campaign-embedding'` (Worker에서 분기 처리할 때 사용)
- `data`: `{ campaignId }` (Worker가 처리에 필요한 최소 데이터)
- `jobId`: 동일 캠페인에 대해 **중복 job 생성을 줄이기 위한 고유 ID** (idempotency에 도움)
- `attempts`: 실패 시 최대 3회 재시도
- `removeOnComplete`: 성공하면 Redis에서 job 기록을 정리(메모리/키 폭증 방지)

---

## 5) (Consumer) EmbeddingWorker가 job을 처리하는 흐름

### 5-1. 큐 구독 선언: `@Processor('embedding-queue')`

파일: `web27-boostcamp/backend/src/queue/workers/embedding.worker.ts`

```ts
@Processor('embedding-queue')
export class EmbeddingWorker extends WorkerHost {
  async process(job: Job): Promise<void> {
    // job.name에 따라 처리 분기
  }
}
```

- `@Processor('embedding-queue')`는 “이 클래스는 embedding-queue를 소비한다”는 선언
- `WorkerHost`를 상속하고 `process(job)`를 구현하면 Nest가 BullMQ Worker를 생성해서 job을 처리

### 5-2. job.name 분기 처리

```ts
if (job.name === 'generate-campaign-embedding') {
  const { campaignId } = job.data as { campaignId: string };
  await this.generateCampaignEmbedding(campaignId);
}
```

- Producer에서 `Queue.add(name, data)`로 넣은 `name`이 여기의 `job.name`으로 들어온다.

### 5-3. 실제 작업: Redis에서 캠페인 조회 → 태그 임베딩 생성 → Redis 업데이트

핵심 로직(요약):

```ts
const campaign = await this.campaignCacheRepository.findCampaignCacheById(campaignId);
if (!campaign?.tags?.length) return;

const embeddingTags: Record<string, number[]> = {};
for (const tagName of campaign.tags) {
  const embedding = await this.mlEngine.getEmbedding(tagName);
  embeddingTags[tagName] = embedding;
}

await this.campaignCacheRepository.updateCampaignEmbeddingTags(campaignId, embeddingTags);
```

- Worker는 DB 대신 **Redis 캐시에서 캠페인/태그를 조회**함
- 임베딩 결과는 다시 Redis JSON 문서의 `$.embeddingTags`에 저장
  - 구현: `JSON.SET campaign:{id} $.embeddingTags "{...}"`

---

## 6) (데이터) job payload 타입은 어디서 관리하나?

파일: `web27-boostcamp/backend/src/queue/types/queue.type.ts`

```ts
export interface CampaignEmbeddingJobData {
  campaignId: string;
  text?: string;
}

export interface BlogEmbeddingJobData {
  blogId: number;
  text: string;
}

export type EmbeddingJobData = CampaignEmbeddingJobData | BlogEmbeddingJobData;
```

실제 운용에서는 “큐 1개에 여러 job 타입을 섞는 방식”도 가능하지만,

- job 종류가 많아지면 분기/타입 안전성이 떨어질 수 있어서
- 큐를 분리하거나(job 종류별 queue), data 타입을 더 명확히 나누는 설계를 고려하는 게 좋다고 한다.

---

## 7) 운영/확장 시 주의사항 (stateless / 오토스케일링 관점)

### 7-1. 워커가 API 서버 프로세스에 같이 뜨는 구조

현재 구조는 `QueueModule`이 `AppModule`에 포함되어 있어:

- **API 서버 인스턴스 수 = 워커 인스턴스 수도 같이 증가**할 수 밖에 없음

장점:
- 배포/운영이 단순(서버 한 벌만 띄우면 됨)

단점:
- 오토스케일링 시 워커도 같이 늘어남
- “API 트래픽 증가”와 “백그라운드 작업 처리량”이 강하게 결합됨

대안:
- worker-only Nest 앱/프로세스를 따로 띄워서 **API와 워커를 분리 스케일링**하기

#### 7-1-1. 왜 이런 한계가 생기나? (원인)

지금 구조에서 `EmbeddingWorker`는 별도 프로세스가 아니라 **API 서버와 같은 Node.js 프로세스 안에서 실행**된다.

- Node.js는 기본적으로 **JS 실행 스레드(이벤트루프)가 1개**.
- BullMQ의 `process(job)`도 결국 그 이벤트루프에서 호출
- 따라서 `process(job)` 안에서 CPU를 오래 쓰는(= 동기적으로 오래 도는) 로직이 있으면,
  - 그 시간 동안 이벤트루프가 블로킹되고
  - HTTP 요청 처리/응답 전송도 같이 지연될 수 있다

> 즉, BullMQ는 “작업을 큐잉하고 분산 가능하게” 해주지만, **같은 프로세스 안에서 자동으로 멀티스레드 병렬화를 해주지는 않는다.**

#### 7-1-2. 어떤 문제가 생기나? (증상/리스크)

이 패턴이 문제가 되는 대표적인 상황:

- **CPU-heavy 작업**(예: 임베딩 생성/대규모 변환/압축/암호화 등)이 `process(job)`에 들어간 경우
- 특정 이벤트에서 job이 한 번에 많이 쌓이는 경우
  - 예: 이 프로젝트는 `ml.model.ready` 이벤트 이후 `loadAllCampaigns()`가 캠페인 수만큼 `embeddingQueue.add(...)`를 수행한다.

가능한 증상:

- API 응답 지연/타임아웃 증가(특히 p95/p99가 튀는 현상)
- 동시 요청 처리량 감소(RPS 하락)
- 헬스체크/인증/DB 호출이 “갑자기” 느려짐(이벤트루프가 막혀서)
- 오토스케일링 시 “API 부하”와 무관하게 워커 작업까지 같이 늘어나 Redis/CPU가 불안정해짐

#### 7-1-3. 어떻게 해결하나? 

해결은 “격리(분리)”와 “부하 제어”로 나뉜다.

1) **워커를 별도 프로세스/컨테이너로 분리 (권장)**
- API 서버: 컨트롤러/HTTP 처리만 담당
- Worker 서버: `@Processor(...)`만 포함해서 job 처리만 담당

효과:
- 워커가 CPU를 쓰더라도 API 이벤트루프를 직접 블로킹하지 않음
- **API와 워커를 독립적으로 스케일링** 가능(오토스케일링 설계가 쉬워짐)

2) **작업 부하를 제어(concurrency/레이트/배치)**
- 워커 처리량을 제한하거나, 작업을 쪼개서 한번에 많은 CPU를 잡아먹지 않게 설계
- 단, 같은 프로세스에서 CPU-heavy 작업이면 근본 해결은 아닐 수 있음(“덜 느리게” 만드는 정도)

3) **CPU-heavy 로직을 worker_threads/별도 서비스로 이동**
- 임베딩 생성처럼 무거운 계산은
  - Node `worker_threads`로 넘기거나,
  - 아예 별도의 ML 서비스(서빙)로 분리

> 결론: “요청-응답과 무거운 작업을 확실히 분리하고 싶다”면 **BullMQ 워커를 별도 프로세스로 분리**하는 것이 정석

---
# 개선

## 목표

- **API 요청 처리**(HTTP)와 **무거운 작업 처리**(임베딩 생성)를 분리해서 이벤트루프 블로킹을 줄이고,
- API/Worker를 **독립적으로 스케일링**할 수 있게 만들기

## 실행 구조 (Before / After)

**Before(동일 프로세스)**
```
API 서버(Node 프로세스 1개)
  ├─ HTTP 서버(AppModule)
  └─ Worker(EmbeddingWorker)도 같이 실행
```

**After(프로세스 분리)**
```
API 컨테이너 (node dist/main.js)
  └─ Producer만(큐에 job 넣기)

Worker 컨테이너 (node dist/worker.main.js)
  └─ Consumer만(큐에서 job 꺼내 처리)
```

## 모듈 구성 변경 (Before / After)

#### Before

- `QueueModule`에서 큐 등록 + Worker provider까지 같이 관리
- `AppModule`이 `QueueModule`을 import → API 부팅 시 Worker도 함께 실행

```ts
// QueueModule (Before)
@Module({
  imports: [
    BullModule.forRootAsync(...),
    BullModule.registerQueue({ name: 'embedding-queue' }),
  ],
  providers: [EmbeddingWorker],
})
export class QueueModule {}
```

#### After

- `QueueModule`은 **큐 인프라만 담당**(연결 + registerQueue + BullModule export)
- Consumer는 `WorkerModule`에서만 provider로 올림

```ts
// QueueModule (After)
@Module({
  imports: [
    BullModule.forRootAsync(...),
    BullModule.registerQueue({ name: 'embedding-queue' }),
  ],
  exports: [BullModule],
})
export class QueueModule {}
```

```ts
// WorkerModule (After)
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    EventEmitterModule.forRoot(),
    RedisModule,
    QueueModule, // BullMQ 연결 + embedding-queue 등록
  ],
  providers: [
    EmbeddingWorker, // @Processor('embedding-queue')
    { provide: MLEngine, useClass: XenovaMLEngine },
    { provide: CampaignCacheRepository, useClass: RedisCampaignCacheRepository },
  ],
})
export class WorkerModule {}
```

## 엔트리포인트 분리 (Before / After)

#### Before

- 엔트리포인트가 `main.ts` 하나뿐이라 “HTTP 서버 + 워커”가 같은 프로세스에서 함께 뜨기 쉬움

#### After

파일: `web27-boostcamp/backend/src/worker.main.ts`

```ts
async function bootstrap() {
  // HTTP 서버 없이 DI 컨테이너만 띄움 (Consumer 전용 프로세스)
  const app = await NestFactory.createApplicationContext(WorkerModule);
  app.enableShutdownHooks();
}
```

## 배포 구성 변경 (Before / After)

#### Before

- 배포에서 backend 컨테이너만 실행 → job 처리도 API 프로세스에 붙어서 실행될 수 있음

#### After

파일: `web27-boostcamp/docker-compose.prod.yml`

```yml
backend-worker:
  image: ${NCR_ENDPOINT:-local}/boostad/backend:${IMAGE_TAG:-deploy}
  command: ['node', 'dist/worker.main.js']
  environment:
    NODE_ENV: ${NODE_ENV:-development}
    REDIS_HOST: ${REDIS_HOST:-localhost}
    REDIS_PORT: ${REDIS_PORT:-6379}
```

