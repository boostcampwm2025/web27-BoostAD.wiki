# 📝 2026-01-06(화) 데일리스크럼 & 오전 회의

> **📅 일자:** 2026년 1월 6일 (화요일)  
> **🕙 시간:** 10:01 ~ 12:02  
> **👥 참석:** `Ash`(박기태), `Jerry`(이세비), `Tomas`(이정훈), `Huni`(차태훈)

---

## 🚀 Executive Summary
금일 회의는 **API 표준화**와 **데이터 파이프라인의 구체화**에 집중했습니다. 프론트엔드와 백엔드 간의 통신 규약(JSON 포맷, Naming Case)을 확정했으며, 특히 SDK에서 수집된 데이터가 DB에 저장되고 대시보드에 표출되기까지의 **데이터 무결성**과 **통계적 정확성**을 확보하기 위한 기술적 의사결정을 내렸습니다.

---

## 1️⃣ 주요 논의 및 의사결정 (Technical Decisions)

### 💡 1. API 응답 포맷 및 네이밍 컨벤션 표준화
* **Context:** 각자 작성해온 API 명세의 응답 필드명과 케이스가 상이하여 통일 필요.
* **Naming Convention:**
    * `Snake_case` (DB/Python 친화적) vs `CamelCase` (JS/Frontend 친화적) 논의.
    * **결정:** 프론트엔드 코드베이스(TypeScript)와의 일관성을 위해 **CamelCase**로 통일.
* **Response Wrapper:** 모든 응답은 아래 표준 객체로 감싸서 전달.
    ```typescript
    // 성공 시
    {
      "success": true,
      "data": { ... }, // 실제 페이로드
      "timestamp": "2026-01-06T10:00:00Z"
    }

    // 실패 시
    {
      "success": false,
      "error": {
        "message": "Internal Server Error"
      },
      "timestamp": "..."
    }
    ```
* **Status Code:** HTTP Status Code(200, 400, 500)를 따르되, Body 내부에 별도의 커스텀 에러 코드는 당장 도입하지 않음.

### 💡 2. ERD 설계 리뷰 및 데이터 저장 전략 (`Ash` 주도)
* **Zone & Blog:**
    * `Blog`: 블로그 자체 정보 (URL, 이름).
    * `Zone`: 블로그 내 광고가 게재될 영역. SDK는 `ZoneKey`를 발급받아 식별함.
    * *확장성 고려:* 추후 한 블로그에 여러 광고 배너가 달릴 경우를 대비해 `Zone` 개념 유지.
* **Log System (ViewLog & ClickLog):**
    * **구조:** `ViewLog`(노출)와 `ClickLog`(클릭) 테이블을 분리하되, `auction_id`를 통해 조인(Join) 가능하도록 설계.
    * **Billing:** `ViewLog`에 당시의 입찰가(`cost`)를 기록하여, 클릭 발생 시 해당 비용을 기준으로 정산 (가격 변동 이슈 방지).
* **[Debate] 클릭 수 집계: 실시간 집계 vs 미리 저장?**
    * *Tomas:* "조회할 때마다 `COUNT(*)`하면 느리지 않나? `Campaign` 테이블에 `total_clicks` 필드를 두고 클릭 때마다 +1 하자."
    * *Ash:* "클릭 때마다 캠페인 테이블에 Lock이 걸리면 **동시성 이슈**로 정합성이 깨질 위험이 크다. 대시보드는 실시간성이 아주 중요하진 않으니, 로그 기반 `COUNT`로 가되 필요하면 캐싱하자."
    * **결정:** **로그 테이블 기반 조회 (`COUNT`) 유지.** 섣부른 최적화보다 데이터 정합성을 우선순위에 둠.

### 💡 3. SDK 행동 데이터(Behavior Data) 처리 범위
* **Context:** "고의도 학습자"를 판단하기 위해 수집한 행동 데이터(스크롤, 체류시간 등)를 서버에 모두 저장해야 하는가?
* **Discussion:**
    * `Ash`: 기획이 변경되어 행동 기반 '전략 수립' 기능이 빠졌다. 구체적인 로그(예: 체류 45초)를 저장해도 보여줄 곳이 없다.
    * `Jerry`: 대시보드에 "코드 복사한 유저에게 노출됨" 같이 보여주면 신뢰도가 높지 않을까? -> 결론: 단순 흥미 요소일 뿐, 필수적이지 않음.
* **Decision:** **서버 저장 최소화.**
    * **SDK 역할:** 행동 데이터를 분석하여 `isHighIntent` (Boolean) 및 `matchingScore` (Number) 계산 완료.
    * **Server 역할:** 구체적 행동 로그는 버리고, **`isHighIntent` 플래그와 `Score`만 `ViewLog`에 저장.**
    * 대시보드에는 "고의도 학습자 대상 노출 여부" 정도만 표시.

### 💡 4. 대시보드 통계 로직 (Math Issue)
* **Topic:** **CTR (노출 대비 클릭률)**을 전체 통계로 보여줄 때의 계산법.
* **Problem:** "각 캠페인의 CTR 평균을 낼 것인가?" (Average of Averages 오류 가능성).
    * 캠페인 A: 노출 10, 클릭 5 (CTR 50%)
    * 캠페인 B: 노출 1000, 클릭 10 (CTR 1%)
    * 단순 평균: (50% + 1%) / 2 = **25.5%** (왜곡됨)
* **Solution:** **가중 평균 (Weighted Average) 적용.**
    * (전체 총 클릭 수 / 전체 총 노출 수) * 100
    * `Tomas`: "확통 시간에 배운 가중평균이 맞다. 분모를 전체 노출로 잡아야 한다."
* **UI 개선:**
    * 모호한 "총 노출수" -> **"전체 캠페인 노출수"**로 명칭 변경.
    * AI가 생성한 무의미한 텍스트("3건 진행 중" 등)는 삭제.

---

## 2️⃣ Action Items (금일 업무)

| 담당자 | 할 일 | 비고 |
| :--- | :--- | :--- |
| **`Jerry`** | **API 명세서 수정** (Response Format 통일) | 점심 식사 직후 완료 예정 |
| **`Ash`** | **ERD 최종 확정** 및 SQL 스크립트 공유 | `Zone` 제외 버전도 고려하여 준비 |
| **`Tomas`** | **Click API 구현** (GET → POST 변경) | 보안 및 시멘틱 이슈로 Method 변경 |
| **`Huni`** | SDK 로직 구현 (행동 데이터 판단 및 플래그 전송) | - |
| **전체** | GitHub Issue/Branch 정리 | 불필요한 브랜치 삭제, Issue 기반 작업 시작 |

---

## 📝 Note & Retrospective
* **Git Strategy:** 브랜치명에 이슈 번호를 강제하지 않음 (`feature/login` 등 자유 형식). 작업 후 병합되면 브랜치는 삭제하여 관리.
* **Collaborative Spirit:** 수학적 계산(가중평균)이나 DB 정합성 문제 등 혼자 결정하기 어려운 부분을 집단지성으로 빠르게 해결함.
* **Next:** 점심 식사 후 각자 맡은 파트(API 수정, ERD 적용, 로직 구현)를 진행하며 슬랙으로 실시간 공유.