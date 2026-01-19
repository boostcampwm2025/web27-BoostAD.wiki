# 📝 2026-01-07(수) 개발팀 데일리스크럼 및 기술 회의

> **📅 일자:** 2026년 1월 7일 (수요일)  
> **🕙 시간:** 09:59 ~ 11:27  
> **👥 참석:** `Ash`(박기태), `Jerry`(이세비), `Tomas`(이정훈), `Huni`(차태훈)

---

## 🚀 개요 (Executive Summary)
금일 회의는 본격적인 구현 단계에 진입하여 발생한 **구체적인 기술적 난관들을 해결**하는 데 집중했습니다.
백엔드에서는 **성능 최적화를 위한 인메모리 캐싱 계층 도입**을 결정했고, 프론트엔드는 **실용적인 FSD 아키텍처**를 확립했습니다. RTB 엔진 파트에서는 **텍스트 유사도 매칭의 범위(태그 vs 본문)**를 명확히 정의하여 개발 범위를 확정했습니다.

---

## 1️⃣ 백엔드 아키텍처 및 데이터 처리 (Backend & Data)

### 💡 1. In-Memory Repository & Caching Layer 도입
* **배경 (Context):** SDK에서 `노출(View)`이나 `클릭(Click)` 이벤트가 발생할 때마다, 해당 경매(`AuctionID`)에 대한 정보를 찾기 위해 **DB Join(BidLog + Campaign + Blog)**을 수행하면 심각한 성능 저하가 우려됨.
* **제안 (`Ash`):**
    1.  **Repository 패턴 적용:** 현재는 개발 속도를 위해 `InMemoryRepository`(Map 자료구조)를 사용하되, 인터페이스를 두어 추후 실제 DB(TypeORM 등)로 교체 시 비즈니스 로직 수정이 없도록 설계 (Dependency Injection).
    2.  **Short-Lived Caching:** 경매가 성사된 직후, `AuctionID`를 Key로 하고 승리한 `Campaign` 정보를 Value로 하는 **임시 캐시(In-Memory/Redis)**를 생성.
* **결정:**
    * 뷰/클릭 로그 저장 시 DB를 조회하지 않고 **캐시 계층**에서 메타데이터를 즉시 조회하여 I/O 비용 최소화.
    * `Ash`가 해당 캐싱 구조의 베이스 코드를 작성하여 `Tomas`에게 공유하기로 함.

### 💡 2. 로그 데이터 저장 구조 최적화
* **검증 로직(Validation):** DTO 검증은 서비스 계층(Controller 진입부)에서 한 번만 수행. 내부 Repository 계층에서는 데이터를 신뢰하고 중복 검증을 생략하여 오버헤드 방지.
* **식별자 보안:**
    * 내부적으로는 Integer 타입의 `id`를 사용하더라도, 외부(SDK)로 노출되는 키는 반드시 **UUID(`ad_key`)**를 사용하여 ID 추측 공격(Enumeration Attack) 방지.
    * API 명세서의 `blog_id` 파라미터를 모두 `ad_key`(또는 `blog_key`)로 변경.

---

## 2️⃣ RTB 엔진 및 매칭 알고리즘 (Engine & AI)

### 💡 3. 태그 추출 및 벡터 유사도 매칭 전략
* **혼선 (Confusion):** "AI 모델이 분석하는 대상이 '블로그 본문 전체'인가, '추출된 태그'인가?"에 대한 이해가 서로 달랐음.
* **기술적 합의 (Consensus):**
    1.  **1단계 (SDK):** 브라우저 성능을 고려하여 SDK가 DOM(H1, H2 태그)을 파싱해 핵심 **키워드(Tag)**만 1차 추출하여 서버로 전송.
    2.  **2단계 (Server/Engine):**
        * `Tomas`가 선정한 **`all-MiniLM-L6-v2` (Transformers.js)** 모델 활용.
        * SDK가 보내준 '추출 키워드'와 광고주가 등록한 '타겟 키워드'를 각각 **임베딩(Vectorization)**.
        * 두 벡터 간의 **코사인 유사도(Cosine Similarity)**를 계산하여 매칭 점수 산출.
* **Tistory 대응:** `Huni`가 티스토리 블로그 하단의 `Tag` 영역(.tag 클래스 등)까지 파싱 범위에 포함하여 정확도 향상 예정.

### 💡 4. 경매(Auction) 데이터 흐름 정의
* **Winner Only:** RTB 엔진의 응답(Decision API)은 '모든 후보 리스트'가 아닌, **'최종 승리자(Winner)'** 정보만 반환. (단, 내부적으로 패배한 입찰 로그도 추후 분석을 위해 저장은 필요함).
* **고의도 데이터:** `isHighIntent`(고의도 여부)와 `MatchingScore`는 `ViewLog` 테이블에 저장하여 대시보드 통계의 근거로 활용.

---

## 3️⃣ 프론트엔드 아키텍처 (Frontend Architecture)

### 💡 5. "Pragmatic FSD" (실용적 FSD 구조) 채택
* **연구 내용 (`Jerry`):** 정석적인 FSD(Feature-Sliced Design)는 `App > Process > Pages > Widgets > Features > Entities > Shared` 등 계층이 너무 세분화되어 있어, 파일 파편화가 심함 (간단한 모달 하나 만드는데 파일 10개 생성).
* **결정:** 우리 프로젝트 규모에 맞게 **계층을 단순화(Custom FSD)**하여 적용.
    * **구조:** `App` (설정) / `Pages` (라우팅) / `Features` (비즈니스 로직) / `Shared` (UI 컴포넌트, 유틸).
    * **원칙:** 화면에 보이는 요소는 `ui` 폴더, 로직은 `model/lib` 폴더로 분리하되, 과도한 추상화(`Entity` 계층 등)는 생략.

---

## 4️⃣ 이슈 정리 및 API 수정 사항

### 💡 6. ERD 및 API 명세 동기화
* **Zone 테이블 삭제:** 어제 회의 결과대로 `Zone` 테이블 제거 및 `Blog` 테이블과 통합. 관련 API 파라미터(`zone_id`) 제거.
* **Click API:** `GET` → `POST` 변경 확정.
* **이미지 처리:** 캠페인 배너 이미지는 추후 Object Storage URL을 저장하는 방식이므로, 현재는 Mock URL 스트링으로 `content` 필드 대체.

---

## ✅ Action Items (금일 업무 계획)

| 담당자 | 상세 업무 내용 | 비고 |
| :--- | :--- | :--- |
| **`Huni`** | **SDK 태그 추출 로직 강화**<br>- H1/H2 태그 외에 티스토리 하단 태그 파싱 로직 추가<br>- 추출된 태그 배열을 API로 전송하는 기능 구현 | - |
| **`Tomas`** | **RTB 엔진 구현 & API 수정**<br>- `Transformers.js` 모델을 활용한 벡터 유사도 로직 구현<br>- API 명세서 최신화 (Zone 제거, UUID 적용) | - |
| **`Ash`** | **In-Memory Cache 구조 구현**<br>- `AuctionID` 매핑을 위한 캐시 레이어 베이스 코드 작성 및 공유<br>- `View/Click` 로그 저장 로직에 캐시 적용 | `Tomas`가 가져다 쓸 수 있도록 모듈화 |
| **`Jerry`** | **FSD 구조 세팅 및 UI 구현**<br>- 정의한 폴더 구조로 프로젝트 리팩토링<br>- 대시보드 메인 레이아웃 및 공통 컴포넌트(Shared) 구현 | 몸 상태 고려하여 컨디션 조절 병행 💊 |

---

## 📝 회고 (Retrospective)
* **소통:** "이거 구현 되나요?"가 아니라 "어떤 구조로 데이터를 주고받을까?"를 논의하며, 서로의 모듈(SDK <-> Server <-> Engine) 간 결합 부분을 명확히 함.
* **현실적 타협:** FSD 아키텍처나 AI 모델 도입에 있어, 이론적인 완벽함보다는 **'이번 주 MVP 납기'**를 최우선으로 하여 스펙을 조정함.