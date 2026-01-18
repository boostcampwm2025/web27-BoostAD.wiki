
## 전체 파이프라인 구조

```mermaid
graph TB
    %% 이벤트 트리거
    PR[Pull Request 생성/업데이트] --> PRCI[pr-ci 워크플로우]
    
    PUSH_FRONT_DEV["Push to develop<br/>(frontend/** 변경)"] --> FRONTDEPLOY_DEV[frontend-deploy 워크플로우<br/>개발 환경]
    PUSH_FRONT_MAIN["Push to main<br/>(frontend/** 변경)"] --> FRONTDEPLOY_PROD[frontend-deploy 워크플로우<br/>프로덕션 환경]
    MANUAL_FRONT[수동 실행<br/>workflow_dispatch] --> FRONTDEPLOY_MANUAL[frontend-deploy 워크플로우]
    
    PUSH_BACK_DEV["Push to develop<br/>(backend/**, nginx/**, docker-compose.yml 변경)"] --> BACKDEPLOY_DEV[backend-deploy 워크플로우<br/>개발 환경]
    PUSH_BACK_MAIN["Push to main<br/>(backend/**, nginx/**, docker-compose.yml 변경)"] --> BACKDEPLOY_PROD[backend-deploy 워크플로우<br/>프로덕션 환경]
    MANUAL_BACK[수동 실행<br/>workflow_dispatch] --> BACKDEPLOY_MANUAL[backend-deploy 워크플로우]
    
    %% PR CI 파이프라인
    subgraph "PR CI Pipeline"
        PRCI --> BACKEND_JOB[Backend Job]
        PRCI --> FRONTEND_JOB[Frontend Job]
        PRCI --> DOCKER_JOB[Docker Build Job]
        
        BACKEND_JOB --> B1[Checkout]
        B1 --> B2[Setup Node 20]
        B2 --> B3[Install Dependencies]
        B3 --> B4[Lint]
        B4 --> B5[Test]
        B5 --> B6[Build]
        
        FRONTEND_JOB --> F1[Checkout]
        F1 --> F2[Setup Node 20]
        F2 --> F3[Install Dependencies]
        F3 --> F4[Patch Rollup Binary]
        F4 --> F5[Lint]
        F5 --> F6[Build]
        
        DOCKER_JOB --> D1[Checkout]
        D1 --> D2[Docker Compose Build]
    end
    
    %% Frontend Deploy 파이프라인
    subgraph "Frontend Deploy Pipeline"
        FRONTDEPLOY_DEV --> FD1[Checkout]
        FRONTDEPLOY_PROD --> FD1
        FRONTDEPLOY_MANUAL --> FD1
        FD1 --> FD2[Setup Python 3.8]
        FD2 --> FD3[Setup Node 20]
        FD3 --> FD4[Install Dependencies]
        FD4 --> FD5[Patch Rollup Binary]
        FD5 --> FD6[Build Frontend]
        FD6 --> FD7[NCP Object Storage 업로드]
        FD7 --> FD8["AWS CLI로 s3 sync<br/>(frontend/dist → NCP Bucket)"]
    end
    
    %% Backend Deploy 파이프라인
    subgraph "Backend Deploy Pipeline"
        BACKDEPLOY_DEV --> BD1[Build-Push Job]
        BACKDEPLOY_PROD --> BD1
        BACKDEPLOY_MANUAL --> BD1
        BD1 --> BD2[Checkout]
        BD2 --> BD3[NCP Container Registry 로그인]
        BD3 --> BD4["Backend 이미지 빌드 & 푸시<br/>(SHA 태그 + deploy 태그)"]
        BD4 --> BD5["Nginx 이미지 빌드 & 푸시<br/>(SHA 태그 + deploy 태그)"]
        
        BD5 --> BD6[Deploy Job]
        BD6 --> BD7[SSH 접속]
        BD7 --> BD8[Git Pull]
        BD8 --> BD9[Docker 로그인]
        BD9 --> BD10[Docker Compose Pull]
        BD10 --> BD11[Docker Compose Up]
    end
    
    %% 스타일링
    classDef eventNode fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef workflowNode fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef prodWorkflow fill:#ffebee,stroke:#b71c1c,stroke-width:3px
    classDef devWorkflow fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef jobNode fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    
    class PR,PUSH_FRONT_DEV,PUSH_FRONT_MAIN,PUSH_BACK_DEV,PUSH_BACK_MAIN,MANUAL_FRONT,MANUAL_BACK eventNode
    class PRCI,FRONTDEPLOY_MANUAL,BACKDEPLOY_MANUAL workflowNode
    class FRONTDEPLOY_PROD,BACKDEPLOY_PROD prodWorkflow
    class FRONTDEPLOY_DEV,BACKDEPLOY_DEV devWorkflow
    class BACKEND_JOB,FRONTEND_JOB,DOCKER_JOB,BD1,BD6 jobNode
```
## CI/CD (GitHub Actions / NCP)

<img width="1892" height="2146" alt="boostad_cicd" src="https://github.com/user-attachments/assets/bc579935-e505-485e-bbe7-59907cee3b48" />


### 목차

- CI (PR 검증): `web27-boostcamp/.github/workflows/pr-ci.yml`
- CD (Frontend 배포): `web27-boostcamp/.github/workflows/front-deploy.yml`
- CD (SDK 배포): `web27-boostcamp/.github/workflows/sdk-deploy.yml`
- CD (Backend/Nginx 배포): `web27-boostcamp/.github/workflows/back-deploy.yml`
- Secrets / Variables 가이드

---

### CI (Pull Request 검증) — `pr-ci.yml`

- 트리거: `pull_request` (base 브랜치 제한 없이 PR이면 실행)
- 목적: PR 단계에서 **빌드/린트/테스트** 및 **Docker 빌드 가능 여부**를 검증
- 구성(병렬 Job)
  - `backend`: lint/test/build 검증
  - `frontend`: lint/build 검증
  - `docker-build`: `docker-compose.yml` 기준 이미지 빌드 검증

---

### CD (배포) 공통 — Branch gating

- 기본 배포 브랜치: `feature/deploy`
- GitHub Actions Variable `DEPLOY_BRANCH`를 설정하면, **해당 브랜치에서만** 배포 워크플로우가 동작합니다. (미설정 시 `feature/deploy`)
- 배포 워크플로우는 `workflow_dispatch`(수동 실행)도 지원합니다.

---

### CD (Frontend 배포 / Object Storage) — `front-deploy.yml`

- 트리거: `frontend/**` 변경 시 push 또는 수동 실행
- 동작 조건: push는 `DEPLOY_BRANCH`일 때만 배포
- 산출물: Frontend 빌드 결과물(정적 파일)
- 배포 방식: NCP Object Storage 버킷으로 업로드(동기화)
- 빌드에 사용되는 Variables
  - `VITE_API_URL`: 프론트가 호출할 API 베이스 URL
  - `VITE_SDK_URL`: 프론트에서 참조할 SDK URL(사용 시)

---

### CD (SDK 배포 / Object Storage) — `sdk-deploy.yml`

- 트리거: `sdk/**` 변경 시 push 또는 수동 실행
- 동작 조건: push는 `DEPLOY_BRANCH`일 때만 배포
- 산출물: SDK 빌드 결과물(배포용 `dist`)
- 배포 방식: NCP Object Storage 버킷의 `sdk/` prefix로 업로드(동기화)
- 빌드에 사용되는 Variables
  - `VITE_API_URL`: SDK가 호출할 API 베이스 URL

---

### CD (Backend/Nginx 배포 / NCR + SSH) — `back-deploy.yml`

- 트리거: `backend/**`, `nginx/**`, `docker-compose.yml` 변경 시 push 또는 수동 실행
- 동작 조건: push는 `DEPLOY_BRANCH`일 때만 배포
- 1) Build & Push
  - Backend/Nginx Docker 이미지를 빌드해 NCP Container Registry(NCR)에 푸시
  - 태그는 커밋 SHA 기반으로 관리
- 2) Deploy
  - GitHub Actions에서 서버로 SSH 접속
  - 서버에서 `DEPLOY_BRANCH` 기준으로 코드를 동기화한 뒤, Docker Compose로 컨테이너를 갱신
  - 배포 시점의 커밋 SHA를 `IMAGE_TAG`로 주입해, 해당 버전의 이미지를 pull 하도록 구성