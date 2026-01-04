> 커밋 / 브랜치 / PR / Issue 관련 규칙

## Commit Convention

```bash
chore: Monorepo 구조 및 workspace 설정 (#이슈번호)

- Backend와 Frontend를 위한 Workspace 구성
- 병렬 개발을 위한 concurrently 설치
- 프로젝트 전체에 적용되는 .gitignore 추가

```

### 🔹 Commit Message Rule

- 형식: `type: 작업 요약 (option #이슈번호)`
- 제목은 한 줄로 간결하게 작성
- 본문에는 변경 사항을 bullet point로 정리

### 🔹 Commit Type

- `feat` : 기능 추가
- `fix` : 버그 수정
- `refactor` : 리팩토링
- `chore` : 환경 설정, 빌드, 패키지 관리
- `docs` : 문서 수정

## Branch Convention

### 🔹 Branch Naming

```bash
feature/기능명
bug/에러명
refactor/리팩토링명

```

### 🔹 Branch Strategy

- `main` : 배포 브랜치
- `develop` : 개발 통합 브랜치
- `feature/*` : 기능 단위 작업 브랜치

## Pull Request Convention

### 🔹 PR 제목 규칙

```
[Feat] 로그인 기능 구현
[Fix] 검색 필터 오류 수정
[Refactor] UserService 구조 개선

```

### 🔹 PR 작성 규칙

- PR 템플릿 사용
- 관련 이슈는 `close: #이슈번호`로 연결
- 작업 내용은 구현 단위 기준으로 작성
- UI 변경 시 스크린샷 또는 데모 첨부 권장

### 🔹 PR Template

```markdown
<!-- PR 제목 예시 : [Feat] 로그인 기능 구현 -->
<!-- PR 제목은 위 형식을 참고 -->
<!-- 필요 없는 내용은 삭제 -->

## 🔗 관련 이슈
- close: #

---

## ✅ 작업 내용
-
-

---

## 📸 스크린샷 / 데모 (옵션)

---

## 🧪 테스트 방법 (옵션)
1.
2.

---

## 💬 To Reviewers

```

## Issue Convention

### 🔹 Error Issue

- 에러 발생 시 즉시 Error Issue 생성
- Error Issue 템플릿 사용 필수

### 🔹 Error Issue Template

```markdown
---
name: Error request
about: Error Issue
title: "[ERROR]"
labels: "bug 🐛"
assignees: 2seb2, chazicer, kitae9999, tomass22
---

## 🐛 에러 요약
예: 로그인 버튼 클릭 시 500 에러 발생

---

## 🔁 에러 발생 상황
1.
2.
3.

---

## 🔍 에러 원인 분석
-

---

## 🛠 에러 해결 방법
- [ ]
- [ ]

---

## 📎 로그 / 스크린샷

```

---

### 🔹 Feature Issue

- 기능 개발 전 Feature Issue 생성
- 작업 단위를 체크리스트로 관리

### 🔹 Feature Issue Template

```markdown
---
name: Feature request
about: Feature Issue
title: "[]"
labels: ''
assignees: 2seb2, chazicer, kitae9999, tomass22
---

## 🚀 설명

---

## 🎯 작업할 내용
- [ ]
- [ ]
- [ ]

---

## ✅ 완료 조건
- [ ] 기능 정상 동작
- [ ] 테스트 통과
- [ ] 문서 업데이트 (필요 시)

---

## 💌 비고

```

---