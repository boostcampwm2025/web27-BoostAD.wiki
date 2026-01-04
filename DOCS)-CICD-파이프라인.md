
## 1. 설계 목표(Why)
### 1.1 신뢰성(Repeatable)
- “어느 커밋이 운영에 올라갔는지”를 **이미지 태그(Git SHA)** 로 명확히 남긴다.
- 서버는 빌드하지 않고 pull만 하게 해서, 서버 환경 차이에 의한 “빌드 성공/실행 실패”를 줄인다.

### 1.2 속도(Feedback loop)
- PR에서 빠르게 실패를 감지하도록 lint/test/build를 CI에서 먼저 수행한다.
- 프론트는 정적 산출물 배포이므로 빌드 후 업로드만 수행해 end-to-end 시간을 최소화한다.

### 1.3 안전(Blast radius)
- 배포는 **배포 브랜치(DEPLOY_BRANCH)** 에서만 동작하게 게이트(gating)한다.
- 수동 실행(`workflow_dispatch`)을 열어두어 긴급 재배포/롤백에 대응한다.

---

## 2. 전체 파이프라인 구조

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

---

## 3. 브랜치/트리거 전략

### 3.1 Deploy Branch Gating (DEPLOY_BRANCH)
- 기본값은 `feature/deploy`
- GitHub 설정에서 **Actions Variable** `DEPLOY_BRANCH`를 만들고 값을 `main` 등으로 바꾸면 배포 브랜치를 쉽게 전환할 수 있다.
- 워크플로우 트리거(`on.push.branches`)는 변수 기반 필터링을 지원하지 않기 때문에,
  - push는 “paths 기준”으로 트리거하고,
  - 실제 job 수행은 `if:` 조건으로 `DEPLOY_BRANCH`에만 실행되도록 게이트한다.

### 3.2 workflow_dispatch
- GitHub Actions 화면에서 **Run workflow** 버튼으로 수동 실행을 가능하게 한다.
- “Re-run”은 기존 run을 재실행하는 것이고, `workflow_dispatch`는 **새 run을 수동으로 생성**한다.

---

## 4. 워크플로우별 상세

## 4.1 PR CI: pr-ci.yml`

### 목적
- PR 단계에서 **백/프론트 빌드 가능 + 테스트 통과**를 검증한다.
### 트리거/게이트
- 모든 브랜치에 대해 PR이 생성된 경우
### 수행 내용
- Backend job
  - Node 20 세팅 → 의존성 설치 → lint → test → build
- Frontend job
  - Node 20 세팅 → 의존성 설치 →(linux용 rollup patch)→ lint → build
- Docker build job
  - `docker compose build`로 컨테이너 빌드 가능 여부 확인

### 도입 이유
- PR CI에서 통과한 커밋만 배포 브랜치에 반영(merge/push)하면 배포 안정성이 크게 올라간다.

---

## 4.2 Frontend CD: front-deploy.yml`

### 목적
- `frontend` 변경분을 빌드한 뒤 정적 산출물(`frontend/dist`)을 **NCP Object Storage**에 업로드한다.

### 트리거/게이트
- Trigger: `push` (paths: `frontend/**`)
- Gate: `github.ref_name == (vars.DEPLOY_BRANCH || 'feature/deploy')` 또는 `workflow_dispatch`

### 업로드 방식
- AWS S3 호환 API를 사용하여 다음 명령을 수행한다.
  - `aws s3 sync frontend/dist s3://$BUCKET --endpoint-url "$ENDPOINT" --delete`

### AWS CLI 버전 고정(중요)
- NCP Object Storage는 환경에 따라 AWS CLI v2와 호환 이슈가 발생할 수 있어,
  - 워크플로우에서 `awscli==1.15.85`(v1)로 고정 설치 후 사용한다.
- 증상 예: `AccessDenied` / 서명 관련 오류 / PutObject 실패 등

### 주의사항
- `--delete`를 사용하므로 **로컬 dist에 없는 파일이 버킷에서 삭제**된다. (의도된 “동기화” 동작)
- 정적 호스팅에서 Public Read가 필요하다면, 객체 ACL이 아니라 **버킷 정책/정적 호스팅 설정**으로 공개 범위를 관리하는 것을 권장

---

## 4.3 Backend CD: back-deploy.yml`

### 목적
- 백엔드/NGINX 이미지를 **NCP Container Registry(NCR)** 에 push하고,
- 배포 서버는 해당 이미지를 pull하여 `docker compose up`으로 실행한다.

### 트리거/게이트
- Trigger: `push` (paths: `backend/**`, `nginx/**`, `docker-compose.yml`)
- Gate: `github.ref_name == (vars.DEPLOY_BRANCH || 'feature/deploy')` 또는 `workflow_dispatch`

### 이미지 태깅 전략
- 기본 태그
  - `boostad/backend:${GITHUB_SHA}`
  - `boostad/nginx:${GITHUB_SHA}`
- 편의 태그(최신 배포 별칭)
  - `boostad/backend:deploy`
  - `boostad/nginx:deploy`

> 실제 배포는 SHA 태그를 사용(정확한 버전 고정)하고, `deploy`는 “최근 배포”를 가리키는 별칭으로 사용한다.

### 서버 배포 방식(pull + up)
서버에서는 다음 순서로 진행한다.
1. `DEPLOY_PATH`로 이동 (예: `/srv/boostad/web27-boostcamp`)
2. git으로 compose 파일 동기화(선택이지만 권장)
3. NCR 로그인
4. `docker compose pull`
5. `docker compose up -d --remove-orphans`

### NGINX Dockerfile 관련 이슈
- NGINX 이미지 빌드 단계에서 `RUN nginx -t`를 실행하면, 빌드 컨테이너 내부에서는 `backend` DNS가 없어 실패할 수 있다.
- 따라서 빌드 단계 검증은 제거하고, 런타임에서 compose 네트워크가 구성된 상태에서 동작하도록 한다.