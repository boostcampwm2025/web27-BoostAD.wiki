# BoostAD SDK 설계 및 가이드

> **개발자 맞춤형 광고를 외부 블로그에 삽입하는 JavaScript SDK**
>
> 본 문서는 BoostAD SDK의 탄생 배경, 기술적 구현, 통합 방법, 트러블슈팅을 포괄하는 완전한 가이드입니다.

---

## 📑 목차

1. [왜 SDK를 만들었는가](#왜-sdk를-만들었는가)
2. [SDK 아키텍처 개요](#sdk-아키텍처-개요)
3. [핵심 기술 스택과 선택 이유](#핵심-기술-스택과-선택-이유)
4. [SDK 동작 원리](#sdk-동작-원리)
5. [외부 블로그 통합 방법](#외부-블로그-통합-방법)
6. [프론트엔드/백엔드 연동](#프론트엔드백엔드-연동)
7. [개발 환경 구축](#개발-환경-구축)
8. [배포 전략](#배포-전략)
9. [트러블슈팅](#트러블슈팅)
10. [성능 최적화](#성능-최적화)
11. [향후 개선 계획](#향후-개선-계획)

---

## 왜 SDK를 만들었는가

### 문제 인식

개발자 커뮤니티에서 블로그 운영은 매우 보편적이지만, 기존 광고 플랫폼은 개발자 콘텐츠에 최적화되지 않았습니다.

**기존 광고 플랫폼의 한계:**

- 구글 애드센스: 일반 대중 대상 광고 (게임, 쇼핑몰 등)
- 기술 블로그와 무관한 광고 → 낮은 클릭률
- 광고주 입장: 개발자 타겟팅 어려움
- 블로거 입장: 수익 미미, 사용자 경험 저하

### 우리의 해결책

**BoostAD**: 개발자가 개발자에게 광고하는 플랫폼

**핵심 가치:**

1. **콘텐츠 매칭**: 글 내용을 분석하여 관련 기술 태그 추출 (TypeScript, NestJS 등)
2. **RTB 경매**: 실시간으로 최적의 광고 선정
3. **간편한 통합**: 2줄의 HTML로 모든 블로그에 적용 가능
4. **비침투적**: 블로거의 사이트 코드 수정 없이 작동

### SDK가 필요한 이유

**왜 iframe이나 단순 API가 아닌 SDK인가?**

| 방식           | 장점                                 | 단점                           | 선택 여부 |
| -------------- | ------------------------------------ | ------------------------------ | --------- |
| **iframe**     | 격리된 환경, 보안                    | DOM 접근 불가 → 태그 추출 불가 | ❌        |
| **API만 제공** | 간단함                               | 블로거가 직접 렌더링 구현 필요 | ❌        |
| **SDK**        | 자동 태그 추출 + 렌더링, 간편한 통합 | 개발 복잡도 증가               | ✅        |

**SDK를 선택한 결정적 이유:**

- 블로거는 `<script>` 태그만 추가하면 끝
- SDK가 페이지 콘텐츠를 자동 분석
- 광고 렌더링, 클릭 추적을 모두 자동 처리

---

## SDK 아키텍처 개요

### 전체 시스템 구조

```
┌─────────────────────────────────────────────────┐
│          외부 블로그 (예: Tistory)               │
│                                                 │
│  <div data-boostad-zone></div>                 │
│  <script src="sdk.js"                          │
│          data-blog-id="mytech-blog"></script>  │
└────────────────┬────────────────────────────────┘
                 │ SDK 로드
                 ▼
┌─────────────────────────────────────────────────┐
│            BoostAD SDK (브라우저)                │
│                                                 │
│  1. DOM 분석 → 태그 추출                        │
│     TagExtractor (h1, article, Tistory 태그)   │
│  2. Backend API 호출                           │
│     DecisionAPIClient (fetch)                  │
│  3. 광고 렌더링                                 │
│     AdRenderer (innerHTML)                     │
│  4. 행동 추적                                   │
│     BehaviorTracker (스크롤, 시간, 복사)        │
└────────────────┬────────────────────────────────┘
                 │ POST /api/sdk/decision
                 ▼
┌─────────────────────────────────────────────────┐
│           Backend API (NestJS)                  │
│                                                 │
│  RTBService: 실시간 입찰 경매                   │
│  ├─ Matcher: 태그 기반 캠페인 필터링            │
│  ├─ Scorer: 점수 계산 (유사도 + CPC)            │
│  └─ Selector: 최고 점수 선택                    │
│                                                 │
│  BidLogRepository: 입찰 기록 저장               │
│  CampaignRepository: 캠페인 조회                │
└─────────────────────────────────────────────────┘
```

### 패키지 구조

```
web27-boostcamp/
├── sdk/               # SDK 패키지 (독립 빌드)
│   ├── src/
│   │   ├── features/
│   │   │   ├── BoostAdSDK.ts          # 메인 클래스
│   │   │   ├── TagExtractor.ts        # 태그 추출
│   │   │   ├── DecisionAPIClient.ts   # API 호출
│   │   │   ├── AdRenderer.ts          # 광고 렌더링
│   │   │   └── BehaviorTracker.ts     # 행동 추적
│   │   ├── shared/
│   │   │   ├── types/                 # 공통 타입
│   │   │   └── config/                # 설정
│   │   └── index.ts                   # 진입점 (IIFE)
│   ├── vite.config.ts                 # Vite 빌드 설정
│   ├── package.json
│   └── dist/sdk.js                    # 빌드 결과물
│
├── backend/           # NestJS 백엔드
│   ├── src/
│   │   ├── rtb/                       # RTB 엔진
│   │   │   ├── rtb.service.ts
│   │   │   ├── sdk.controller.ts      # SDK 전용 엔드포인트
│   │   │   └── bid-log.repository.ts  # BidLog 저장소
│   │   └── campaign/                  # 캠페인 관리
│   └── public/sdk.js                  # SDK 정적 서빙
│
```

---

## 핵심 기술 스택과 선택 이유

### 1. TypeScript

**선택 이유:**

- SDK는 외부 블로거가 사용 → 타입 안정성 필수
- 런타임 에러 최소화 (블로거 페이지에서 에러 발생 시 신뢰 상실)
- IDE 자동완성 지원 → 개발 생산성

### 2. Vite (빌드 도구)

**Webpack vs Rollup vs Vite**

| 도구    | 빌드 속도 | 번들 크기 | IIFE 지원 | 선택 |
| ------- | --------- | --------- | --------- | ---- |
| Webpack | 느림      | 큼        | 복잡함    | ❌   |
| Rollup  | 보통      | 작음      | 쉬움      | ⚠️   |
| Vite    | 매우 빠름 | 작음      | 내장      | ✅   |

**Vite의 장점:**

- Rollup 기반이지만 더 빠른 빌드
- IIFE 포맷 한 줄 설정
- Terser 압축 내장
- 환경변수 주입 간편

### 3. IIFE (Immediately Invoked Function Expression)

**ES6 Module vs CommonJS vs IIFE**

| 포맷       | 브라우저 지원   | 번들링 필요 | 전역 노출 | 선택 |
| ---------- | --------------- | ----------- | --------- | ---- |
| ES6 Module | 최신 브라우저만 | ✅          | 복잡함    | ❌   |
| CommonJS   | Node.js 전용    | ✅          | 불가      | ❌   |
| IIFE       | 모든 브라우저   | ❌          | 쉬움      | ✅   |

**IIFE의 장점:**

- `<script>` 태그로 바로 로드 가능
- 전역 스코프 오염 방지
- IE11 등 레거시 브라우저 지원

### 4. MutationObserver (SPA 대응)

**Polling vs setInterval vs MutationObserver**

| 방식             | 반응 속도 | CPU 부하 | 정확도 | 선택 |
| ---------------- | --------- | -------- | ------ | ---- |
| Polling          | 느림      | 높음     | 낮음   | ❌   |
| setInterval      | 보통      | 높음     | 보통   | ⚠️   |
| MutationObserver | 즉시      | 낮음     | 높음   | ✅   |

**MutationObserver의 장점:**

- DOM 변화를 실시간 감지 (이벤트 기반)
- React Router 페이지 이동 대응
- 100ms debounce로 불필요한 호출 방지 → 성능 우수

**구현 전략:**

- 초기 로드 시 zone 체크 후 즉시 MutationObserver 시작
- DOM 변화 감지 시 100ms debounce 적용하여 광고 로드

### 5. Terser (코드 압축)

**UglifyJS vs Terser vs esbuild**

| 도구     | 압축률 | 속도      | ES6 지원 | 선택 |
| -------- | ------ | --------- | -------- | ---- |
| UglifyJS | 높음   | 느림      | ❌       | ❌   |
| Terser   | 높음   | 빠름      | ✅       | ✅   |
| esbuild  | 낮음   | 매우 빠름 | ✅       | ⚠️   |

**Terser 압축 결과:**

- 개발 빌드: ~50KB (소스맵 포함)
- 프로덕션: ~15KB (gzip 압축 시 ~5KB)
- 약 70% 크기 감소

### 6. NestJS ServeStaticModule

**Nginx vs Express Static vs NestJS ServeStaticModule**

| 방식              | 복잡도 | 통합성 | 개발 편의성 | 선택 |
| ----------------- | ------ | ------ | ----------- | ---- |
| Nginx             | 높음   | 분리   | 낮음        | ❌   |
| Express           | 보통   | 통합   | 보통        | ⚠️   |
| ServeStaticModule | 낮음   | 통합   | 높음        | ✅   |

**ServeStaticModule의 장점:**

- NestJS 프로젝트에 바로 통합
- 별도 서버 불필요
- 개발 환경과 배포 환경 동일

---

## SDK 동작 원리

### 전체 플로우

```
[1] 블로그 페이지 로드
     ↓
[2] SDK 스크립트 로드 (async)
     ↓
[3] DOM 로드 완료 대기
     ↓
[4] data-boostad-zone 요소 감지
     ├─ 있음 → [5] 자동 모드 실행
     └─ 없음 → [6] 재시도 + MutationObserver 대기
     ↓
[5] 자동 모드
     ├─ 1) 페이지 콘텐츠 분석 (TagExtractor)
     ├─ 2) 태그 추출 (h1, article, Tistory 태그)
     ├─ 3) Decision API 호출 (fetch)
     ├─ 4) 광고 렌더링 (AdRenderer)
     └─ 5) 행동 추적 시작 (BehaviorTracker)
     ↓
[7] 사용자 행동 감지
     ├─ 스크롤 50% 이상 → +20점
     ├─ 스크롤 80% 이상 → +30점
     ├─ 체류 시간 1분 → +30점
     └─ 코드 복사 → +5점/회
     ↓
[8] 70점 도달 시 2차 광고 요청
     ├─ behaviorScore: 실제 점수
     ├─ isHighIntent: true
     └─ 광고 재렌더링
     ↓
[9] 광고 클릭 시
     ├─ Click 추적 API 호출
     ├─ BidLog 저장
     └─ 새 탭에서 광고 페이지 오픈
```

### 1. 태그 추출 (TagExtractor)

**전략: 다중 소스 결합**

- h1/h2: 글의 주제 파악
- Tistory 태그: 블로거가 직접 지정한 태그 (정확도 높음)
- article 본문: 본문에 반복 등장하는 키워드

**Tistory 태그 추출:**

- `.tags a`, `.tag-list a`, `a[rel="tag"]`, `.entry-tags a` 등 여러 셀렉터 시도
- 첫 번째 매칭되는 셀렉터 사용
- 중복 제거 후 반환

### 2. Decision API 호출

**요청 형식:**

```
POST /api/sdk/decision
{
  "blogKey": "mytech-blog",
  "tags": ["TypeScript", "NestJS", "Backend"],
  "postUrl": "https://blog.example.com/nestjs-tutorial",
  "behaviorScore": 0,
  "isHighIntent": false
}
```

**응답 형식:**

```
{
  "status": "success",
  "data": {
    "campaign": {
      "id": "campaign-6",
      "title": "NestJS 마스터 클래스",
      "content": "실무 중심의 NestJS 강의...",
      "imageUrl": "https://...",
      "targetUrl": "https://...",
      "tags": ["NestJS", "TypeScript", "Backend"]
    },
    "explain": "매칭된 태그: NestJS, TypeScript, Backend (3개)",
    "score": 125.5
  }
}
```

### 3. RTB 경매 (Backend)

**3단계 경매 프로세스:**

1. **Matcher**: 태그 매칭 (similarity >= 0.4인 캠페인 필터링)
2. **Scorer**: 점수 계산
3. **Selector**: 최고 점수 캠페인 선택

**점수 계산 공식:**

```
총점 = CPC점수 + 유사도점수 + 행동점수

CPC점수 = CPC * 300
유사도점수 = Similarity * 100
행동점수 = BehaviorScore * 2
```

**Fallback 캠페인:**

- 후보가 없으면 특정 ID의 기본 캠페인 반환
- `similarity: 0`으로 설정하여 다른 후보보다 우선순위 낮음

### 4. 행동 추적 (BehaviorTracker)

**점수 계산:**

- 스크롤 80% 이상: +30점
- 스크롤 50% 이상: +20점
- 체류 시간 1분당: +30점 (최대 40점)
- 코드 복사 1회당: +5점

**70점 임계값:**

- 스크롤 80% (30점) + 체류 2분 (60점) = 90점 → 진지한 독자
- 스크롤 50% (20점) + 체류 2분 (60점) = 80점 → 관심있는 독자
- **70점 이상 = 고의도 사용자로 판정**

### 5. SPA 대응 (MutationObserver)

**문제:**

- React 앱은 `DOMContentLoaded` 이후에 DOM 렌더링
- SDK가 로드될 때 `data-boostad-zone` 요소 없음

**해결: MutationObserver 활용**

- 초기 로드 시 zone 체크 후 즉시 MutationObserver 시작
- DOM 변화를 실시간 감지 (100ms debounce 적용)
- React Router 페이지 이동 시에도 자동 대응

**동작 시나리오:**

- 일반 HTML 페이지: 초기 로드 시 즉시 광고 표시
- React 초기 로딩: MutationObserver가 DOM 렌더링 감지 → 광고 로드
- React Router 이동: MutationObserver가 DOM 변화 감지 → 광고 로드

---

## 외부 블로그 통합 방법

### 티스토리 블로그 예시

**1단계: 스킨 편집 열기**

- 관리자 → 꾸미기 → 스킨 편집

**2단계: HTML 수정**

글 본문 아래에 광고 영역 추가:

```html
<div data-boostad-zone></div>
```

페이지 끝에 SDK 추가:

```html
<script
  src="https://kr.object.ncloudstorage.com/boostad-sdk-dev/sdk/sdk.js"
  data-blog-id="mytech-blog"
  async
></script>
```

**3단계: 저장 및 확인**

- 글 페이지에서 F12 → Console 확인
- `[BoostAD SDK] 로드 완료` 메시지 확인
- 광고 카드 렌더링 확인

---

## 프론트엔드/백엔드 연동

### 데이터 플로우

```
External Blog (Tistory 등)
  ↓ SDK 로드
SDK (IIFE)
  ↓ Decision API 호출
Backend API (NestJS)
  ↓ RTB 경매
Redis Cache (Campaign)
  ↓ 캠페인 조회
MySQL (Campaign DB)
```

### API 엔드포인트

**1. SDK Decision API**

- `POST /api/sdk/decision`
- Request: blogKey, tags, postUrl, behaviorScore, isHighIntent
- Response: campaign, explain, score

**2. Click Tracking API**

- `POST /api/click/track`
- Request: campaignId, campaignName, url
- Response: redirectUrl

---

## 개발 환경 구축

### 로컬 개발 설정

**1. SDK 개발 서버**

```bash
cd sdk
npm install
npm run dev  # watch 모드로 자동 빌드
```

**2. Backend 실행**

```bash
cd backend
npm install
npm run start:dev  # SDK를 /sdk.js로 서빙
```

**3. 테스트 페이지 실행**

### 환경변수 설정

**sdk/.env:**

```env
VITE_API_URL=http://localhost:3000
```

**backend/.env:**

```env
CORS_ORIGIN=*
PORT=3000
```

---

## 배포 전략

### 프로덕션 배포 구조

```
NCP Object Storage (CDN)
  - SDK 파일 호스팅
  - Public Read 권한
  - Cache-Control: max-age=31536000
  ↓
외부 블로그 (전 세계)
  - SDK 로드
  ↓ API 호출
NCP Server (Docker)
  - Backend API
  - MySQL
  - Redis
```

### GitHub Actions 워크플로우

**SDK 배포:**

1. Checkout 코드
2. Node.js 설치
3. npm install & build
4. 환경변수 주입 (VITE_API_URL)
5. NCP Object Storage 업로드

### 배포 체크리스트

**SDK 배포 전:**

- `npm run build:prod` 성공 확인
- 빌드 파일 크기 확인 (15KB 이하)
- 로컬 테스트 페이지에서 동작 확인

**Backend 배포 전:**

- CORS 설정 확인 (`CORS_ORIGIN=*`)
- RTB 엔진 테스트
- BidLog 저장 확인
- Fallback 캠페인 존재 확인

---

## 트러블슈팅

> 트러블 슈팅 과정은 사실 실제 티스토리 상에는 https 인증이 된 url만 삽입이 가능했기에 초기에는 로컬호스트의 주소에 https 인증을 해주지 못해, 배포후에만 테스트가 가능하여 한계가 있었다. 이를 보완하기 위하여 로컬에서의 https 인증을 통한 로컬 sdk 삽입으로 버그 수정이 전에 비해 비약적으로 효율이 올라갔다.

### 1. SDK가 로드되지 않음

**증상:**

- `window.DevAd is undefined`
- Console에 에러 없음

**원인:**

- SDK 스크립트 URL 오류
- CORS 정책 위반

**조치:**

- Network 탭에서 sdk.js 요청 상태 확인
- 200 OK가 아니면 URL 수정
- CORS 에러 시 Backend CORS 설정 확인

### 2. 광고가 표시되지 않음

**원인 1: data-boostad-zone 요소 없음**

- 올바른 속성: `data-boostad-zone`
- 잘못된 예: `data-devad-zone`

**원인 2: 태그 추출 실패**

- 페이지에 기술 키워드가 있는지 확인
- `<h1>`, `<article>` 태그 사용 확인
- Tistory 태그 영역 존재 확인

**원인 3: Backend API 오류**

- Backend 로그 확인
- Fallback 캠페인 존재 확인
- Redis/MySQL 연결 상태 확인

### 3. SPA에서 광고가 안 뜸

**원인:**

- `data-boostad-zone` 요소가 SDK 로드 후 생성됨
- MutationObserver가 작동하지 않음

**조치:**

- SDK 스크립트를 `<body>` 끝에 배치 (React root보다 먼저)

### 4. 2차 광고 요청이 안 됨

**원인:**

- BehaviorTracker가 시작되지 않음
- 이벤트 리스너 등록 실패

**조치:**

- 스크롤 이벤트 발생 확인
- 페이지 높이가 충분한지 확인 (스크롤 불가능하면 0점)

### 5. CORS 에러

**원인:**

- Backend CORS 설정 누락
- Preflight 요청 실패

**해결:**

- Backend에서 `origin: '*'` 설정
- 프로덕션: 특정 origin만 허용

---

## 성능 최적화

### 1. 번들 크기 최적화

**현재 크기:**

- 개발 빌드: ~50KB
- 프로덕션: ~15KB
- Gzip 압축: ~5KB

**최적화 기법:**

- Terser 압축 (console.log 제거, 변수명 단축)
- Tree-shaking (사용하지 않는 코드 제거)

### 2. 네트워크 최적화

**비동기 로딩:**

- `<script async>` 사용 → HTML 파싱과 병렬 다운로드

**CDN 캐싱:**

- `Cache-Control: public, max-age=31536000`
- 1년 동안 브라우저 캐시 사용

**Debouncing:**

- 클릭 로그를 배치로 전송 (1초 간격)

### 3. DOM 조작 최적화

**DocumentFragment 사용:**

- 여러 DOM 조작을 한 번에 처리

**이벤트 위임:**

- 부모 요소에 하나의 리스너만 등록

### 4. 메모리 관리

**Lazy Initialization:**

- 필요할 때만 인스턴스 생성

**리소스 정리:**

- MutationObserver disconnect
- BehaviorTracker stop
- debounceTimer clearTimeout

---

## 향후 개선 계획

### 분석 및 모니터링

- Sentry 에러 추적
- Google Analytics 통합 (노출 횟수, CTR, 체류 시간)

---

## 참고 자료

### 공식 문서

- [Vite 공식 문서](https://vitejs.dev/guide/)
- [NestJS ServeStaticModule](https://docs.nestjs.com/recipes/serve-static)
- [MDN - MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)
- [MDN - IIFE](https://developer.mozilla.org/en-US/docs/Glossary/IIFE)

---

## 마치며

BoostAD SDK는 개발자가 개발자를 위해 만든 광고 플랫폼의 핵심입니다.

**핵심 가치:**

- 간편한 통합 (2줄의 HTML)
- 자동 콘텐츠 매칭 (태그 추출)
- 고의도 사용자 타겟팅 (행동 추적)
- 실시간 경매 (RTB)

**기술적 도전:**

- IIFE 패턴으로 전역 오염 방지
- MutationObserver로 SPA 대응
- 2단계 광고 요청 (일반 → 고의도)
- Terser 압축으로 5KB 달성

---
