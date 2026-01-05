# 데일리스크럼
> **📅 일자: 2025-12-17 (수요일)  
⏰ 시간: 10:01 ~ 11:17  
👥 참석: `Ash`, `Jerry`, `Tomas`, `Huni`**
> 

## 💬 오늘의 회의 내용

### 논의할 사항
1. 어제 한 일 공유
2. SDK 번들링 및 서빙 방식 논의
3. 오브젝트 스토리지 및 CDN 배포 전략
4. Mock 데이터 수정 필요 사항
5. 디버그 패널 데이터 저장 방식
6. 데모 발표 자료 작성 분담

### 논의 및 결정 사항
💡**어제 한 일 공유**
- `Jerry`
    - 어제는 기본적인 작업만 진행
    - 컬러, 레이아웃 작업 전 단계
    - FSD 구조에 대해 추가 학습 필요
    - 오늘 본격적으로 작업 예정
- `Tomas`
    - 기본적인 RTB 엔진 구성 완료
    - Postman으로 테스트 진행
    - Mock 데이터의 태그와 내용이 명시적으로 매칭되지 않는 부분 발견
    - RTB 엔진 확장성 고려 중 (어려움 있음)
    - 디버그 패널 데이터 저장 방식에 대한 질문 있음
- `Huni`
    - 프론트엔드 작업 진행 중
    - AI의 도움을 많이 받아 작업 (프로토타입이므로 대부분 버려질 코드)
    - SDK 번들링 방식 변경 제안
- `Ash`
    - 서버 확장 및 배포 구조 고민 중
    - 오브젝트 스토리지 + CDN 방식 검토

💡**SDK 번들링 및 서빙 방식**
*기존 방식의 문제점**
- NestJS에서 JavaScript 형식으로 작성 시 제약이 많음
- 로직 분리가 어렵고 파일이 방대해짐
- 여러 파일을 함께 렌더링해야 하는 문제

**변경된 방식**
- 프론트엔드에 별도 SDK 폴더 생성
- Vite 같은 빌드 도구를 사용하여 TypeScript로 작성
- 빌드를 통해 단일 sdk.js 파일로 번들링
- 번들링된 파일을 백엔드로 서빙하는 방식

**장점**
- 정제된 JavaScript 파일만 백엔드에 저장 (가벼움)
- 로직 분리가 용이
- CDN에 배포할 파일도 쉽게 관리 가능

💡**오브젝트 스토리지 및 CDN 배포 전략**
**오브젝트 스토리지**
- 네이버 클라우드의 오브젝트 스토리지 사용 (AWS S3와 유사)
- 정적 파일을 서버 인스턴스에 종속시키지 않음
- 스케일 아웃 시 유리한 구조

**CDN 연결**
- 오브젝트 스토리지에 SDK 파일 업로드
- CDN과 연결하여 서빙
- 사용자가 SDK 스크립트 태그를 삽입하면 CDN에서 로드

**배포 플로우**
1. 프론트엔드에서 SDK 번들링
2. 번들링된 파일을 오브젝트 스토리지에 업로드
3. CDN을 통해 서빙
4. 블로그/포스트에서 스크립트 태그로 로드
5. SDK와 백엔드 서버 간 통신 시작

💡**Mock 데이터 수정 필요 사항**
- 현재 Mock 데이터의 태그와 콘텐츠 내용이 명시적으로 매칭되지 않음
- 예: "NestJS 풀스택" 글에 NestJS, TypeScript 태그가 있지만 TypeScript가 콘텐츠에 명시적으로 없음
- 태그에 해당하는 키워드가 제목이나 본문에 명시적으로 포함되도록 수정 필요
- RTB 엔진 테스트 시 정확도 향상을 위해 필요

💡**디버그 패널 데이터 저장 방식**
**고민 사항**
- 디버그 패널에서 경매 결과를 보여주는 방식
- Decision(의사결정) 과정의 결과를 어디에 저장할지

**옵션 1: 데이터베이스 저장**
- 의사결정 결과를 DB에 저장
- 나중에 조회하여 디버그 패널에 표시

**옵션 2: 변수/맵 객체 저장**
- 의사결정 결과를 메모리에 저장 (Map 객체 등)
- SDK 호출 시 함께 전달

**결정 필요**
- 오후 4시에 Thomas와 Huni가 별도 논의 예정

💡**시니어리뷰 제출 자료 작성**
**발표 자료 구조**
- 1~3: 우리가 만들 주제
- 4~5: 서비스 타겟, 실험 목적
- 6: 핵심 가치 (Pain Point, Wow Point 포함)

**작성 분담 (사다리 타기 결과)**
- 1번 (우리가 만들 주제): Jerry
- 2번: Huni
- 3번: Ash
- 4번 (프로토타입 개발 예상 일정과 계획): Thomas

**작성 기한**
- 오늘 자정(12시) 전까지 각자 맡은 부분 작성
- 완성된 버전 확인 후 수정 사항 있으면 Slack 공유
- 내일 아침까지 최종 수정
- 제출 기한: 내일 11:30 전 
(마스터클래스, 피드백 검토 시간 고려)

**기타 사항**
- 팀 성장 목표, 개인 역할은 팀 빌딩 때 작성한 내용 활용
- GPT로 문체 정리 예정

💡**환경 변수 관리**
- 하드코딩된 경로는 환경 변수로 변경
    - 🚨localhost 하드코딩 X → env에 환경변수로!
- 개발 시: `.env` 파일 사용
- 배포 시: Docker Compose에서 변수 주입
- SDK 백엔드 경로 등 명명을 명확하게 (`SDK_BACKEND_LOCATION` 등)

---

## ✅ 오늘의 할 일

### 오늘의 팀 할 일

> **전체**
> 
- 자료 작성 (오늘 자정까지 1차 완성)
- 각자 맡은 부분 진행 마무리하기
    
### **오늘 각자 할 일**
> `Ash`
> 
- 오브젝트 스토리지 세팅
- CDN 연결 작업
- 배포 환경 구축
- 발표 자료 3번 작성

> `Jerry`
> 
- Mock Blog Post 페이지 본격 개발
- 레이아웃 잡기
- 발표 자료 1번 작성 (우리가 만들 주제)

> `Huni`
> 
- SDK 번들링 구조 구현
- SDK 폴더 세팅
- 발표 자료 2번 작성
- Decision 데이터 저장 방식 논의 (16시, Tomas와)

> `Tomas`
> 
- RTB 엔진 확장성 개선
- Mock 데이터 수정
- 환경 변수 적용
- 발표 자료 4번 작성 (프로토타입 개발 예상 일정과 계획)
- Decision 데이터 저장 방식 논의 (16시, Huni와)

---

# 1차 회의
> **📅 일자: 2025-12-17 (수요일)  
⏰ 시간: 04:05 ~ 05:00  
👥 참석: `Jerry`, `Tomas`, `Huni`**
> 

## 💬 오늘의 회의 내용

### 논의할 사항
1. `Tomas` → `Hunnie` response 값
2. RTB 엔진 계산 식 변경
3. 입찰 후보 Campaign들의 데이터 형태 정의

### 논의 및 결정 사항
💡 **`Tomas` → `Hunnie` response 값**
```json
Tag {
  id: number;
  name: string;
}

//요청
{
	tags: Tag,
	blogId: string,
	url: string
}
```

```json
// 응답

{
	winner: PlusCampaign,
	candidates: PlusCampagin[],
}
```

💡**RTB 엔진 계산 식 변경**
- 컨텍스트 기반이라는 주장에 더 맞게끔 식을 아래처럼 결정
- rank = CPC * matchCount**3
ex. 600 * 8

💡**입찰 후보 Campaign들의 데이터 형태 정의**
```json
{
	"winner": {
	    "id": "campaign-6",
	    "title": "NestJS로 Typescript로 백엔드 서버 구축하기",
	    "content": "Node.js 기반 NestJS와 Typescript로 효율적이고 확장 가능한 서버 만들기",
	    "image": "/img/nestjs.png",
	    "url": "https://inflearn.com/course/nestjs-server",
	    "tags": [
	      { "id": 6, "name": "NestJS" },
	      { "id": 2, "name": "TypeScript" }
	    ],
	    "explain": "~의 태그가 전달되었고 이렇게 매칭되어서 선택되었습니다.",
	    "score": 1200,
	},
	"candidates": [
		{
	    "id": "campaign-8",
	    "title": "NestJS로 Typescript로 백엔드 서버 구축하기",
	    "content": "Node.js 기반 NestJS와 Typescript로 효율적이고 확장 가능한 서버 만들기",
	    "image": "/img/nestjs.png",
	    "url": "https://inflearn.com/course/nestjs-server",
	    "tags": [
	      { "id": 6, "name": "NestJS" },
	      { "id": 2, "name": "TypeScript" }
	    ],
	    "explain": "~의 태그가 전달되었고 이렇게 매칭되어서 선택되었습니다.",
	    "score": 1200,
		},
		{
	    "id": "campaign-9",
	    "title": "NestJS로 Typescript로 백엔드 서버 구축하기",
	    "content": "Node.js 기반 NestJS와 Typescript로 효율적이고 확장 가능한 서버 만들기",
	    "image": "/img/nestjs.png",
	    "url": "https://inflearn.com/course/nestjs-server",
	    "tags": [
	      { "id": 6, "name": "NestJS" },
	      { "id": 2, "name": "TypeScript" }
	    ],
	    "explain": "~의 태그가 전달되었고 이렇게 매칭되어서 선택되었습니다.",
	    "score": 1200,
		},
		...
	]
}
```

💡**`.env` 내용 한 번 더 확인**
```bash
VITE_API_BASE_URL=http://localhost:3000
```