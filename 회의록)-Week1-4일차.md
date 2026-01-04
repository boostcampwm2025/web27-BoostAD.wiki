- 오프라인 회의(11:30 ~ 06:50)

---

# 오프라인 회의

> **📅 일자: 2025-12-11 (목요일)  
⏰ 시간: 11:30 ~ 06:50  
👥 참석: `Ash`, `Jerry`, `Tomas`, `Huni`**
> 

## 💬 오늘의 회의 내용

### 논의할 사항

1. 주제 세부화 해서 확실히 결정
2. 결정된 주제에 따른 MVP 선정
3. 디자인 결정
4. 데모 준비
    - 서비스 목적과 기능
        - 해결하고자 하는 문제/상황
        - 이 서비스를 왜 만들어야 하는지, 완성도의 기준이나 목표 수준
        - 단순한 기능 나열이 아닌, 사용자 관점에서의 흐름으로 정리
    - 타겟 유저 정의 및 확보 계획
        - 타겟 유저의 구체적 정의
        - 실제 사용성 테스트가 가능한 수준으로 유저를 확보할 수 있는 계획
    - 기획 문서 및 공유 수준
        - 외부인이 보아도 서비스 개요와 흐름을 이해할 수 있는 수준의 기획안

### 논의 및 결정 사항
💡**각자 생각한 주제 및 타겟층 논의**
> `Ash`

- 작은 시장을 노리자
- 인프런, 개발 유튜버를 광고주로
- 개발 블로그를 작성하는 블로거를 퍼블리셔로
- 가격에 따른 낙찰률과 같이 시각화하자
- 전략은 많은 선택지를 주지 말고, 템플릿으로 제공하자
- 위치 기반으로 광고를 보여주면 어떨까

> `Tomas`

- 전략은 많은 선택지를 주지 말고, 템플릿으로 제공하자
- 위치 기반으로 광고를 보여주면 어떨까

> `Huni`

- 실시간보다는 히스토리로 보여주면 어떨까
- 소규모나 초보로 제한을 두면, 실질적인 광고 중개가 어려울 것 같음
- 대시보드나 로그를 바탕으로
→ 어떤 광고가 효과적, 어떤 배치가 좋은지 제공
- 프로모드로 전략을 자세히 세우는 것도 좋을 듯!
- 우리의 차별점은 실시간 낙찰/패찰 로그!

> `Jerry`

- 소규모를 타겟층을 대상으로 한정해, 기술적인 부분을 경험하는 것을 목표로
- 전략을 선택지로 제공하자

💡**최종 팀 주제 및 타겟층 결정**
**`Ash`의 제안을 베이스로 MVP 뽑아보기로~!**
[프로젝트제안서](https://www.notion.so/2c61dbafa8688051b4c8f2ccc8cfb642?pvs=21) 

**프로젝트 한 줄 정의**  
학습·자기계발 콘텐츠(강의, 유튜브, 뉴스레터 등)를 만드는 크리에이터가 블로그·커뮤니티·문서 등에서 실제로 콘텐츠를 깊게 보는 사용자를 대상으로, 행동 데이터를 기반으로 자신의 강의/채널을 입찰해 노출하는 광고·추천 플랫폼.
이번 6주 프로젝트에서는 그중 개발자 기술 블로그 × 개발 강의·개발 유튜버 도메인에 집중해 MVP를 구현한다.
(아키텍처와 개념은 요리, 재테크, 외국어 등 다른 학습 도메인으로 확장 가능하도록 설계)

**타겟층**  
- 광고주
    - 인프런, 유데미등 온라인 플랫폼에 강의를 올린 개인, 코딩 유튜버, 강의 플랫폼 마케팅팀 ⇒ 추가적인 유입 경로를 확보하고 싶은 누구나
- 퍼블리셔
    - 구글 애드센스에 더해 부가적인 수익을 얻고 싶은 개발/테크 블로거
    - 넓은 타겟을 대상으로 하지 않아 구글의 높은 트래픽 심사기준에 도달하지 못하지만 트래픽 퀄리티 자체는 높은 블로거

**핵심 주제**  
특정 타깃층에 광고 중개 서비스

**얻을 수 있는 예상 효과**  
저예산 마케팅, 잠재 고객 확보

💡**데모 1-1번) 해결하고자 하는 문제/상황에 대한 근거 찾아보기**
- `Jerry`
    
    **문제1: 맥락 없는 광고 노출**
    
    - 기존 광고는 사용자 쿠키와 연관해 보여주는 경우가 많아 글과의 맥락이 부족한 경우가 있다.
    - 개발자가 "nest.js" 관련 글을 읽는데 "다이어트 보조제" 광고가 뜨기도 한다.
    
    **문제2: 광고주 접근성 장벽**
    
    - 기존 광고는 광고주가 접근하기에 불편하다.
    - Google 등의 대형 플랫폼 광고는 세팅이 복잡하고 알고리즘이 불투명해서 소규모 강의 제작자나 개인 크리에이터가 진입하기 어렵다
    - 높은 경쟁으로 예산이 빠르게 소진되지만, 실제 관심 있는 사람에게 도달했는지 확신할 수 없다.
    
    **문제3: 너무 넓은 타겟팅**
    
    - 기존 대형 플랫폼의 관심사 타겟팅은 너무 넓다.
    
    **문제4: 퍼블리셔의 수익화 장벽**
    
    - 기존 퍼블리셔가 광고를 띄우기까지 기준이 까다롭다.
    - AdSense는 일정 트래픽 기준이 있고, 승인 과정이 까다롭다.
    - 소규모 블로그는 수익화 자체가 어렵고, 승인받아도 단가가 매우 낮다.
    
    **문제 5: 행동 데이터의 미활용**
    
    - 코드를 복사했는지, 끝까지 읽었는지, 어느 구간에서 이탈했는지 등의 귀중한 행동 데이터가 수익화나 콘텐츠 개선에 활용되지 못한다.
- `Ash`
    
    **1. 기존 광고는 쿠키(프로필) 위주라, 글·콘텐츠 맥락이 부족하다**
    
    - 기존 디스플레이 / 퍼포먼스 광고는 **쿠키·개인 프로필 기반 타겟팅**에 의존
    - 그 결과:
        - 페이지 내용과 동떨어진 광고 노출
        - 브랜드 세이프티 이슈
        - 개인정보/프라이버시 논란
    - 최근에는 "사용자가 지금 보고 있는 콘텐츠 맥락"에 맞춰 노출하는 컨텍스트(콘텐츠 기반) 타겟팅이 다시 중요해지고 있다
    
    근거 기사:
    
    - "As cookies phase out, contextual targeting provides a compliant, scalable way to reach users based on real-time content signals rather than personal identifiers."
    - "Contextual targeting is quickly becoming the go-to solution for a cookieless world."
    
    **2. 광고주 입장에서 Google Ads는 러닝커브가 높고, 운영이 어렵다**
    
    - Google Ads는 기능이 강력한 만큼, 개념/설정이 복잡하고 계속 최적화를 해줘야 해서
    - 소규모 광고주나 초보자에게는 진입장벽·학습 부담이 크다
    
    근거 기사:
    
    - "Using Google Ads, however, has a learning curve."
    - "Google Ads may initially seem simple, but mastering the platform requires an in-depth understanding of various tools and strategies."
    - "Google Ads is 'too complicated' and needs to do more to simplify the platform for its users."
    
    **3. 너무 넓은 범위에 뿌려져서, 전환 가능성이 낮은 유저에게 예산이 샌다**
    
    - 브로드 매치 / 자동화 전략 / 볼륨 위주의 세팅 때문에:
        - 관심 없는 유저에게까지 광고가 노출되고
        - **무의미한 클릭(irrelevant clicks)** 이 많이 발생해서
        - 예산 대비 전환·매출이 기대만큼 나오지 않는다
    
    근거 기사:
    
    - "Before rewriting every ad or rebuilding every campaign, it pays to plug the biggest leak: irrelevant clicks."
    - "Google's automation favors broad match keywords, but they can easily waste budget on irrelevant queries."
    
    **4. 퍼블리셔 입장에서 AdSense 승인·유지 기준이 까다롭고, 리스크가 크다**
    
    - AdSense 퍼블리셔가 되려면:
        - **고품질·오리지널 콘텐츠**, 정책 준수, 사이트 구성 요건 등을 충족해야 함
        - 정책 위반 시 **광고 중단 / 계정 비활성화 / 추후 참여 불가**까지 갈 수 있다
    - 소규모 블로그·퍼블리셔에게는 "기준도 까다롭고, 한 번 잘못 걸리면 바로 수익이 끊기는 리스크"로 인식
    
    근거:
    
    - "If you fail to comply with these policies, we reserve the right to disable ad serving to your site and/or disable your AdSense account at any time."
    - "To be eligible for Google AdSense, the publisher must be at least 18 years old, have a website with high-quality, original content, and meet the AdSense program policies."
- `Huni`
    
    **문제 1: 맥락 없는 광고 노출**
    
    - 기존 광고는 사용자 쿠키 기반으로 작동하여 현재 읽는 글과 무관한 광고가 노출됨
    - 개발자가 "NestJS 튜토리얼"을 읽는데 과거 검색 이력 때문에 "여행 상품" 광고가 뜨는 경우
    - 근거: 맥락 기반 광고가 행동 기반 대비 CPC 48% 낮고, 73%의 사용자가 선호
    
    **문제 2: 광고주 접근성 장벽**
    
    - Google Ads 등 대형 플랫폼은 설정이 복잡함 (20개 이상 옵션)
    - 소규모 강의 제작자/개인 크리에이터가 진입하기 어려움
    - 알고리즘이 불투명해서 왜 이겼는지/졌는지 알 수 없음
    - 근거: Google 공식 인정 "Ads가 너무 복잡", 62% 중소기업 이탈
    
    **문제 3: 넓은 타겟팅 (효과 부족)**
    
    - "프로그래밍 관심사" 타겟팅 = 90%는 구경만 하는 사람
    - "지금 진짜 공부하는 사람"에게만 도달하기 어려움
    - 예산 낭비, 낮은 전환율 (2~4%)
    - 근거: Nielsen 연구 - 정밀 타겟팅 ROAS 10배 차이
    
    **문제 4: 블로거 진입 장벽 (AdSense)**
    
    - 승인 대기: 1~2주, 6개월 운영 권장
    - 거절 시 3~4주 후 재신청, 사유 불명확
    - 실제 수익화까지 1개월 이상 소요
    - 근거: AdSense 공식 가이드 및 커뮤니티
- `Tomas`
    
    **문제 1) 쿠키 기반 광고 → 맥락 부족**
    
    Ad Fatigue 논문 핵심 인용:
    
    - "Researchers agree that this significant phenomenon is characterized by a lapse in attention, reduced emotional involvement, and impaired memory retention, ultimately causing the effectiveness of advertisements to decline."
    - "Ads that were intrusive and irrelevant led to a significant rise in negative feelings such as frustration and annoyance among participants. This emphasizes the need for relevant and considerate ad placement."
    
    연구 결과 (2년 간 200가구 조사):
    
    - **고빈도 광고 노출 → 30% 참여도 감소**
    - **관련성 있는 광고 → 27% 브랜드 회상 증가**
    - 부적절한 광고 노출 시 **ad avoidance 행동 증가** (광고 차단, 스킵, 부정적 피드백)
    
    **문제 2) 광고주 접근성 장벽**
    
    Mayple 자료 핵심 인용:
    
    - "Many small businesses 'find it hard to get noticed or achieve similar results with much smaller budgets'"
    - "Many small businesses face constraints in hiring in-house experts or agencies"
    - "Many small businesses are 'overwhelmed by tools, platforms, and strategies'"
    
    구체적 어려움:
    
    - 제한된 예산으로 대기업과 경쟁 불가
    - 마케팅 도구·플랫폼의 다양성에 압도됨
    - 플랫폼 설정 및 성과 측정 복잡도 높음
    - 전문 에이전시 고용 불가능
    
    **문제 3) 너무 넓은 타깃팅 범위 → 기대치 미달**
    
    Ad Fatigue 논문 분석:
    
    - "Ads that are irrelevant or poorly targeted can fail to engage consumers, leading to disinterest and fatigue."
    - "The 'spray and pray' strategy in digital advertising is not only ineffective but can also harm brand perception and engagement."
    
    결과:
    
    - **낮은 CTR(클릭률)**: 타깃팅 부정확으로 인한 클릭 감소
    - **낮은 전환율**: 불관련 광고는 구매 의도 감소
    - **광고 회피 증가**: 광고 차단 소프트웨어 사용 급증
    
    **문제 4) 퍼블리셔 진입 장벽 (승인 기준 까다로움)**
    
    - AdSense: 최소 15–30개 고품질 포스트 + 글당 500–1500자 요구
    - 최소 월간 트래픽/개설 기간 등 엄격한 기준
    
    결과: 소규모·초기 블로거는 **수익화 경로가 거의 없음** → 동기 부족 → 블로그 활동 중단

💡**데모 1-2번) 서비스를 만들어야 하는 이유에 대한 근거 찾아보기**
- 근거: Google 공식 인정 "Ads가 너무 복잡", 62% 중소기업 이탈
- 근거: 쿠키 기반 광고는 사용자 데이터를 기반으로 광고를 뿌린다는 느낌이라 현재 글의 맥락과 불일치하는 광고를 보여줘 광고 피로를 키우고 효과를 떨어뜨린다
- 근거: AdSense: 최소 15–30개 고품질 포스트 + 글당 500–1500자 요구하고 최소 월간 트래픽/개설 기간 등 엄격한 기준이 있어서 초기 사용자가 접근하기 힘들다
- 근거: 소상공인들은 데이터 과부하에 시달리고 있다. 알고리즘들은 큰 기업을 선호한다.
    - "The average local business owner doesn't have the time or analytics background to translate these into actionable insights. They're told they need to "test, learn, and optimize"—but that requires a level of data literacy and continuous experimentation most don't have the bandwidth for."
- 광고가 왜 이렇게 나가는지 보여주면 신뢰와 효과가 올라간다.
    - "왜 이 광고를 보는지"를 투명하게 설명해 주면, 플랫폼을 신뢰하는 이용자에 한해 광고 효과가 오히려 더 좋아질 수 있다는 실험 결과가 있다.
- 단순한 설정을 통해 서비스를 이용할 수 있게 한다.
    - 직관적이고 사용자 친화적인 UI를 통해 복잡하다는 인식을 주지 않고, 시간적으로나 피로도 면으로 차별점을 가져간다.
- 승인 과정에서 즉시 승인 한 후, sdk 설치를 하고, 자동으로 확인하는 구조로 가져가면 퍼블리셔 입장에서 승인 복잡성이 내려갈 것이라고 생각한다.

💡**데모 1-3번) 사용자 관점에서의 흐름**
> 퍼블리셔

1. 블로그 URL, 카테고리, 주제 태그 만으로 간단하게 가입
2. 코드 복사 → 티스토리 HTML 붙여넣기 → "완료" 클릭을 통해 SDK 설치 과정과 승인 과정을 간편화.
3. 대시보드를 통해 입찰 히스토리를 확인 가능하며, 수익이 어떻게 발생하였는지 확인 가능
4. 사용자가 직접 대시보드를 통해 전략 효과를 확인하여 인사이트를 얻어 다음 광고 게시시에 사용 가능.

> 광고주

1. 이미지, 제목, URL, 주제 태그 만을 입력하여 간단하게 가입하거나 추가 고급 설정으로 전략 수립 가능
2. 입찰 결과 및 클릭 횟수, 전환 횟수 등을 대시보드를 통해 확인 가능
3. 대시보드 결과를 반영하여 입찰 전략 조정
    - 각각의 전략별로 대시보드 확인 가능
    - 각 전략별 지표를 한눈에 확인 가능

💡**데모 2-1번) 타겟 유저의 구체적 정의**
> 광고주

- 인프런, 유데미등 온라인 플랫폼에 강의를 올린 개인
- 코딩 유튜버, 강의 플랫폼 마케팅팀
- 개발 강의나 영상을 홍보하고 싶은 사람
- IT관련 제품 홍보 (+ ali, temu, coupang)
- ⇒ 추가적인 유입 경로를 확보하고 싶은 누구나

> 퍼블리셔

- 개발자, IT 블로거
- 구글 애드센스에 더해 부가적인 수익을 얻고 싶은 개발/테크 블로거
- 넓은 타겟을 대상으로 하지 않아 구글의 높은 트래픽 심사기준에 도달하지 못하지만 트래픽 퀄리티 자체는 높은 블로거

💡**데모 2-2번) 실제 사용성 테스트가 가능한 수준으로 유저를 확보할 수 있는 계획**
- 네이버 부스트캠프에서 학습 블로그를 운영하는 캠퍼들을 대상으로 시범 운영

💡**데모 발표 자료 준비 및 발표자 선정**
<img width="800" height="400" alt="1주차 데모 발표자 선정" src="https://github.com/user-attachments/assets/e4a0711c-fb73-4e97-ab27-208d448b8fd1" />

- 발표자: `Jerry`

## ✅ 다음 할 일

- `Huni` 내일 예비군

| 담당자 | 할 일 | 기한 |
| --- | --- | --- |
| `Jerry` | 데모 준비 | 12/12 오전 |
| `Ash`  
`Tomas` | 데모 발표자료 추가할 내용 있으면 추가
질의응답 준비 | 12/12 오전 |