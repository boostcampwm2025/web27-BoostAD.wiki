# HTTPS 및 CloudFlare 적용 아키텍처

## 📚 목차

1. [개요](#1-개요)
2. [HTTPS란 무엇인가](#2-https란-무엇인가)
3. [아키텍처 결정 과정](#3-아키텍처-결정-과정)
4. [SSL 인증서 발급 방법 비교](#4-ssl-인증서-발급-방법-비교)
5. [CloudFlare 아키텍처 상세](#5-cloudflare-아키텍처-상세)
6. [도메인 및 DNS 설정](#6-도메인-및-dns-설정)
7. [Nginx 설정 상세](#7-nginx-설정-상세)
8. [CORS 설정](#8-cors-설정)
9. [배포 프로세스](#9-배포-프로세스)
11. [테스트 및 검증](#10-테스트-및-검증)
12. [트러블슈팅](#12-트러블슈팅)

---

## 1. 개요

### 1.1 배경 및 목적

BoostAD 프로젝트에서 HTTPS를 적용해야 했던 주요 이유:

1. **티스토리 블로그 SDK 로드**: 티스토리는 HTTPS 페이지이므로, HTTP SDK는 Mixed Content 에러로 차단됨
2. **광고주/퍼블리셔 대시보드 보안**: 사용자 인증 정보 및 결제 정보 암호화 필요
3. **브라우저 신뢰도**: 최신 브라우저는 HTTP 사이트에 "안전하지 않음" 경고 표시

### 1.2 프로젝트 요구사항

- **프론트엔드**: NCP Object Storage 정적 호스팅 파이프라인 유지
- **백엔드**: NCP 서버 + Nginx + NestJS 구조 유지
- **SDK**: 외부 블로그(티스토리)에서 HTTPS로 로드 가능

### 1.3 최종 구조 다이어그램

```mermaid
graph TB
    User[사용자 브라우저] -->|HTTPS| CF[CloudFlare Edge Server]

    CF -->|"Workers (Host 헤더 변경)"| OBS[NCP Object Storage<br/>프론트엔드]
    CF -->|Proxy| Nginx[Nginx<br/>NCP 서버]

    Nginx -->|Reverse Proxy| Backend[NestJS Backend]
```

---

## 2. HTTPS란 무엇인가

### 2.1 HTTP vs HTTPS

| 특성 | HTTP | HTTPS |
|------|------|-------|
| 암호화 | ❌ 평문 통신 | ✅ SSL/TLS 암호화 |
| 포트 | 80 | 443 |
| 보안 | 중간자 공격 취약 | 중간자 공격 방지 |
| 브라우저 표시 | "안전하지 않음" | 🔒 자물쇠 아이콘 |

### 2.2 SSL/TLS 인증서

- **인증서의 역할**: 서버가 진짜임을 증명
- **CA (Certificate Authority)**: 신뢰할 수 있는 제3자 인증 기관
- **공개키/개인키 암호화**: 비대칭 암호화 방식

### 2.3 HTTPS가 필수인 이유

1. **브라우저 경고**: Chrome, Safari 등 주요 브라우저가 HTTP 사이트에 경고 표시
2. **Mixed Content 차단**: HTTPS 페이지에서 HTTP 리소스 로드 차단
3. **SEO 순위**: Google 검색 알고리즘에서 HTTPS 우대
4. **법적 요구사항**: GDPR, 개인정보보호법 준수

### 2.4 Mixed Content란?

```
HTTPS 페이지 (안전)
  → HTTP 리소스 요청 (불안전)
  → 브라우저 차단!
```

**실제 사례:**
- 티스토리(HTTPS) → SDK(HTTP) → ❌ 차단
- 티스토리(HTTPS) → SDK(HTTPS) → ✅ 허용

---

## 3. 아키텍처 결정 과정

### 3.1 초기 고민: 모놀리식 vs 분리형

#### 옵션 A: Nginx에서 전부 처리 (모놀리식)

```
Nginx 서버
  ├─ 프론트엔드 정적 파일 서빙 (/var/www/html)
  └─ 백엔드 API 프록시 (/api)
```

**장점:**
- 설정 간단
- 도메인 1개로 가능
- SSL 인증서 1개만 필요

**단점:**
- ❌ Object Storage 배포 파이프라인 폐기
- ❌ 서버 트래픽 증가 (정적 파일 포함)
- ❌ CDN 효과 상실
- ❌ 서버 디스크 사용

#### 옵션 B: 프론트/백엔드 분리 (✅ 선택)

```
프론트: www.boostad.site → Object Storage
백엔드: api.boostad.site → NCP 서버
```

**장점:**
- ✅ Object Storage 파이프라인 유지
- ✅ 서버 부하 감소 (API만 처리)
- ✅ CDN 효과 유지
- ✅ 확장성 우수

**단점:**
- 도메인 관리 필요
- CORS 설정 필요
- 설정 복잡도 증가

### 3.2 왜 분리형을 선택했는가?

#### 1. 이미 구축된 인프라 활용
- Object Storage 배포 파이프라인
- GitHub Actions 자동화
- S3 sync 기반 빌드 산출물 업로드

#### 2. 서버 리소스 효율
```
정적 파일 트래픽 예상:
- 프론트 빌드 결과: 2MB
- DAU: 100명
- 일일 트래픽: 2MB × 100 = 200MB

API 트래픽 예상:
- 평균 응답 크기: 10KB
- DAU: 100명
- 일일 트래픽: 10KB × 100 = 1MB

→ 200배 트래픽 차이!
```

#### 3. 확장성
- 프론트와 백엔드 독립 배포
- 나중에 CDN 추가 가능
- 서버 Scale-out 시 백엔드만 증설

---

## 4. SSL 인증서 발급 방법 비교

### 4.1 Let's Encrypt (서버 직접 발급)

**방식:**
```bash
# Certbot 설치
sudo apt-get install certbot python3-certbot-nginx

# 인증서 발급
sudo certbot --nginx -d api.boostad.site

# 자동 갱신 (90일마다)
sudo certbot renew
```

**장점:**
- 무료
- 자동 갱신 가능
- 신뢰도 높음

**단점:**
- 서버에 Certbot 설치 필요
- 443 포트 개방 필요
- DNS 설정 복잡
- 갱신 실패 시 서비스 중단 위험

### 4.2 CloudFlare Proxy (✅ 선택)

**방식:**
```
CloudFlare가 중간에서 SSL 처리
브라우저 ↔ CloudFlare(HTTPS) ↔ 서버(HTTP)
```

**장점:**
- ✅ 서버 설정 불필요
- ✅ Certbot 설치 불필요
- ✅ 443 포트 개방 불필요
- ✅ 자동 갱신 (영구)
- ✅ DDoS 방어 포함
- ✅ CDN 효과

**단점:**
- CloudFlare 의존성
- Origin(서버)은 HTTP (보안 약화)

### 4.3 왜 CloudFlare를 선택했는가?

#### 1. 개발 편의성 비교

**Let's Encrypt:**
```
1. 도메인 구매
2. DNS A 레코드 설정
3. Certbot 설치
4. SSL 발급 (도메인 소유 확인)
5. Nginx 443 포트 설정
6. 자동 갱신 Cron 설정
총 소요 시간: 2-3시간
```

**CloudFlare:**
```
1. 도메인 구매
2. CloudFlare 등록
3. DNS A 레코드 추가 (Proxy ON)
총 소요 시간: 30분
```

#### 2. 운영 편의성
- SSL 갱신 걱정 없음
- 서버 재시작 불필요
- 방화벽 80 포트만 열면 됨

#### 3. 부가 기능
- DDoS 방어 (무료)
- 글로벌 CDN (무료)
- 트래픽 분석 (무료)

#### 4. 비용
- 둘 다 무료!
- CloudFlare가 관리 비용 절감

---

## 5. CloudFlare 아키텍처 상세

### 5.1 전체 흐름도

```mermaid
sequenceDiagram
    participant Browser as 사용자 브라우저
    participant CF as CloudFlare
    participant Workers as CloudFlare Workers
    participant OBS as Object Storage
    participant Nginx as Nginx (NCP)
    participant Backend as NestJS

    Browser->>CF: (1) HTTPS 요청<br/>www.boostad.site
    CF->>Workers: (2) Workers 실행
    Workers->>Workers: (3) Host 헤더 변경
    Workers->>OBS: (4) Object Storage 요청
    OBS-->>Workers: (5) 정적 파일 응답
    Workers-->>Browser: (6) HTTPS 응답

    Browser->>CF: (7) API 요청<br/>api.boostad.site
    CF->>Nginx: (8) HTTP 프록시<br/>(80 포트)
    Nginx->>Backend: (9) Reverse Proxy<br/>(3000 포트)
    Backend-->>Nginx: (10) JSON 응답
    Nginx-->>CF: (11) HTTP 응답
    CF-->>Browser: (12) HTTPS 응답
```

### 5.2 프론트엔드: CloudFlare Workers

#### 문제 상황

```
CloudFlare → Object Storage 요청 시
Host 헤더: www.boostad.site
Object Storage 기대값: boostad-frontend-dev.s3-website.kr...
→ 불일치 → 403 Forbidden
```

#### 해결 방법

**CloudFlare Workers 코드:**
```javascript
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  // 1. 요청 URL 파싱
  const url = new URL(request.url)

  // 2. Object Storage 엔드포인트로 변경
  url.hostname = "boostad-frontend-dev.s3-website.kr-standard.nhncloudservice.com"

  // 3. 새로운 요청 생성 (Host 헤더 자동 변경됨)
  const newRequest = new Request(url, request)

  // 4. Object Storage에서 응답 가져오기
  const response = await fetch(newRequest)

  return response
}
```

#### Workers를 쓰는 이유
- CloudFlare 무료 플랜: Host Header Rewrite 불가
- Workers: 하루 10만 건 무료 (충분)
- 서버 부하 없음 (CloudFlare Edge에서 처리)

### 5.3 백엔드: CloudFlare Proxy

#### DNS 설정

```
Type: A
Name: api
Target: 110.165.16.250 (NCP 서버 IP)
Proxy: ON (주황색 구름 ☁️)
```

#### 동작 과정

```
1. 브라우저 → CloudFlare: HTTPS (443)
2. CloudFlare → Nginx: HTTP (80)
3. Nginx → Backend: HTTP (3000)
4. 응답 역순으로 전달
```

---

## 6. 도메인 및 DNS 설정

### 6.1 도메인 구매

- **도메인**: `boostad.site`
- **구매처**: 가비아
- **비용**: 연 3,000원
- **선택 이유**: `.site` TLD가 저렴하고 기억하기 쉬움

### 6.2 네임서버 변경

```
가비아 기본 네임서버
  ↓ 변경
CloudFlare 네임서버
  - ava.ns.cloudflare.com
  - bob.ns.cloudflare.com
```

**설정 방법:**
1. CloudFlare에 도메인 추가
2. CloudFlare가 제공하는 네임서버 2개 복사
3. 가비아 DNS 관리 페이지에서 네임서버 변경
4. 10분~24시간 대기 (DNS 전파)

### 6.3 DNS 레코드 설정

#### 프론트엔드 (www, 루트)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| AAAA | www | 100:: (더미) | ON ☁️ |
| AAAA | @ | 100:: (더미) | ON ☁️ |

- IPv6 더미 주소 사용 (Workers가 실제 처리)
- Proxy ON: CloudFlare가 중간에서 처리

#### 백엔드 (api)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | api | 110.165.16.250 | ON ☁️ |

- NCP 서버 실제 IP
- Proxy ON: HTTPS 변환

### 6.4 DNS 전파 확인

```bash
# www 서브도메인
nslookup www.boostad.site

# api 서브도메인
nslookup api.boostad.site

# CloudFlare IP 확인 (104.x.x.x 또는 172.x.x.x)
```

**소요 시간:** 10분~24시간

---

## 7. Nginx 설정 상세

### 7.1 전체 설정 파일

**`nginx/default.conf`:**
```nginx
# CloudFlare 실제 IP 추출
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 103.22.200.0/22;
set_real_ip_from 103.31.4.0/22;
set_real_ip_from 141.101.64.0/18;
set_real_ip_from 108.162.192.0/18;
set_real_ip_from 190.93.240.0/20;
set_real_ip_from 188.114.96.0/20;
set_real_ip_from 197.234.240.0/22;
set_real_ip_from 198.41.128.0/17;
set_real_ip_from 162.158.0.0/15;
set_real_ip_from 104.16.0.0/13;
set_real_ip_from 104.24.0.0/14;
set_real_ip_from 172.64.0.0/13;
set_real_ip_from 131.0.72.0/22;
real_ip_header CF-Connecting-IP;

server {
    listen 80;
    server_name api.boostad.site;

    location / {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;

        # 클라이언트 정보 전달
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # HTTPS 프로토콜 고정 (CloudFlare가 변환)
        proxy_set_header X-Forwarded-Proto https;

        # WebSocket 지원 (필요시)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_cache_bypass $http_upgrade;
    }
}
```

### 7.2 주요 설정 설명

#### 1. server_name 지정
```nginx
server_name api.boostad.site;
```
- 여러 도메인 운영 시 Virtual Host 개념
- 해당 도메인으로 들어온 요청만 처리

#### 2. CloudFlare 실제 IP 추출
```nginx
set_real_ip_from 173.245.48.0/20;
real_ip_header CF-Connecting-IP;
```
- CloudFlare IP 범위 명시
- 실제 클라이언트 IP를 `$remote_addr`에 저장
- 로깅 및 보안 정책에 필요

#### 3. HTTPS 프로토콜 고정
```nginx
proxy_set_header X-Forwarded-Proto https;
```
- NestJS가 HTTPS 인식하도록
- 리다이렉트 URL 생성 시 `https://` 사용

#### 4. 80 포트만 열기
```nginx
listen 80;
# 443 포트 불필요! CloudFlare가 처리
```
- 서버 방화벽에서 80번 포트만 개방
- CloudFlare가 443 → 80 변환

---

## 8. CORS 설정

### 8.1 CORS란?

```
www.boostad.site (Origin A)
  → api.boostad.site (Origin B)
  → 브라우저가 차단! (다른 도메인)
```

**Same-Origin Policy:**
- 보안상 다른 도메인 간 요청 차단
- 프로토콜, 도메인, 포트 모두 일치해야 허용

### 8.2 CORS 허용 설정

**`docker-compose.yml`:**
```yaml
environment:
  CORS_ORIGIN: "https://www.boostad.site,https://boostad.site,*"
```

**설명:**
- `www.boostad.site`: 프론트 도메인
- `boostad.site`: 루트 도메인
- `*`: 티스토리 등 외부 도메인 (SDK용)

### 8.3 NestJS CORS 처리

**`backend/src/main.ts`:**
```typescript
const corsOrigin = process.env.CORS_ORIGIN || '*';

app.enableCors({
  origin: corsOrigin.split(',').map(o => o.trim()),
  credentials: true,
});
```

---

## 9. 배포 프로세스

### 9.1 GitHub Actions CI/CD

```mermaid
graph LR
    A[git push] --> B[GitHub Actions]
    B --> C[Docker 이미지 빌드]
    C --> D[NCP Container Registry 푸시]
    D --> E[서버에서 pull]
```

### 9.2 서버 배포 (수동)

```bash
# 1. SSH 접속
ssh user@110.165.16.250

# 2. 코드 업데이트
git pull origin feature/deploy

# 3. Docker 이미지 pull
docker-compose pull

# 4. 컨테이너 재시작
docker-compose up -d

# 5. 로그 확인
docker-compose logs -f nginx backend
```

### 9.3 배포 확인

```bash
# API Health Check
curl https://api.boostad.site/api/healthz

# 프론트 접속
open https://www.boostad.site
```

---

## 10. 테스트 및 검증

### 10.1 DNS 전파 확인

```bash
nslookup www.boostad.site
# CloudFlare IP (104.x.x.x) 확인

nslookup api.boostad.site
# CloudFlare IP 확인
```

### 10.2 SSL 인증서 확인

1. 브라우저 주소창 자물쇠 🔒 클릭
2. "인증서 정보" 확인
3. 발행자: CloudFlare Inc.

### 10.3 API 통신 테스트

```bash
curl -I https://api.boostad.site/api/healthz
# HTTP/2 200
# content-type: application/json
```

### 10.4 프론트 → 백엔드 통신

1. 개발자 도구 (F12) → Network 탭
2. API 요청 확인
3. CORS 에러 없는지 확인

### 10.5 티스토리 SDK 테스트

1. 티스토리 블로그 접속
2. SDK 로드 확인 (`<script src="https://sdk.boostad.site/...">`)
3. 광고 배너 표시 확인
4. Mixed Content 에러 없음 확인

---

## 11. 트러블슈팅

### 11.1 Object Storage 403 Forbidden

**에러:**
```xml
<Error>
  <Code>AccessForbidden</Code>
  <Message>CORSResponse: This CORS request is not allowed...</Message>
</Error>
```

**원인:** Host 헤더 불일치

**해결:** CloudFlare Workers 사용

---

### 11.2 CORS 에러

**에러:**
```
Access to XMLHttpRequest at 'https://api.boostad.site/api/campaigns'
from origin 'https://www.boostad.site' has been blocked by CORS policy
```

**원인:** CORS_ORIGIN 설정 누락

**해결:**
```yaml
# docker-compose.yml
environment:
  CORS_ORIGIN: "https://www.boostad.site"
```

---

### 11.3 Mixed Content 에러

**에러:**
```
Mixed Content: The page at 'https://tistory.com/...' was loaded over HTTPS,
but requested an insecure resource 'http://sdk.boostad.site/...'
```

**원인:** HTTP URL 사용

**해결:** 모든 URL을 HTTPS로 변경
