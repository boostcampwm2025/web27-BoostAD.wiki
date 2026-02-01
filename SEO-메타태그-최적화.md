## 개요

BoostAD 프로젝트에 SEO를 적용한 과정을 정리함. 처음에는 구글에서 "BoostAD"를 검색해도 아무것도 안 나왔는데, SEO 작업 후에는 검색 결과에 바로 노출되기 시작함.

---

## 문제 상황

프로젝트 초기에는 SEO 같은 건 신경도 안 쓰고 기능 개발만 했음. 그러다 어느 정도 서비스가 완성되고 나서 구글에 "BoostAD" 검색해봤는데... 우리 사이트가 아예 안 나옴.

왜 안 나오나 찾아보니까 검색 엔진이 우리 사이트를 아예 모르는 상태였음. SPA라서 `index.html`에 `<title>` 하나만 덜렁 있었고, 구글봇 입장에서는 이 사이트가 뭐하는 곳인지 전혀 알 수가 없었던 것.

---

## 구글봇은 어떻게 동작하는가?

SEO를 이해하려면 구글봇이 어떻게 웹사이트를 수집하는지 알아야 함.

### 크롤링 과정

```
1. 구글봇이 웹사이트 방문
          ↓
2. robots.txt 확인 (크롤링 허용/차단 규칙)
          ↓
3. 허용된 페이지들 크롤링
          ↓
4. sitemap.xml 참고해서 추가 페이지 발견
          ↓
5. 각 페이지의 메타태그, 콘텐츠 분석
          ↓
6. 검색 인덱스에 저장
```

즉, 구글봇에게 "우리 사이트는 이런 곳이고, 이런 페이지들이 있어"라고 알려주는 게 SEO의 핵심임.

---

## 해결 방법

### 1. robots.txt 생성

구글봇이 사이트에 처음 방문하면 가장 먼저 `robots.txt`를 찾음. 이 파일이 없으면 봇 입장에서는 "여기 들어가도 되나?" 확신이 없는 상태.

```txt
# BoostAD robots.txt
User-agent: *
Allow: /

# 비공개 페이지 크롤링 제외
Disallow: /advertiser/dashboard/
Disallow: /advertiser/campaign-create
Disallow: /publisher/dashboard/
Disallow: /publisher/onboarding/
Disallow: /payment/

# Sitemap 위치
Sitemap: https://www.boostad.site/sitemap.xml
```

**설정 의도:**
- `Allow: /`: 기본적으로 모든 페이지 크롤링 허용
- `Disallow`: 로그인 후에만 접근 가능한 대시보드, 결제 페이지 등은 크롤링 제외 (어차피 로그인 안 하면 볼 수 없는 페이지들)
- `Sitemap`: 사이트맵 위치 알려줌

### 2. sitemap.xml 생성

robots.txt만으로는 구글봇이 어떤 페이지가 있는지 다 파악하기 어려움. sitemap.xml로 "우리 사이트에는 이런 페이지들이 있어"라고 명시적으로 알려줌.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <!-- 메인 페이지 -->
  <url>
    <loc>https://www.boostad.site/</loc>
    <lastmod>2026-01-29</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>

  <!-- 인증 페이지 -->
  <url>
    <loc>https://www.boostad.site/auth/login</loc>
    <lastmod>2026-01-29</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://www.boostad.site/auth/register</loc>
    <lastmod>2026-01-29</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

**설정 의도:**
- `priority`: 메인 페이지가 가장 중요하니까 1.0, 나머지는 0.8
- `changefreq`: 메인은 자주 바뀔 수 있으니 weekly, 로그인/회원가입은 거의 안 바뀌니까 monthly
- 대시보드 같은 비공개 페이지는 sitemap에 안 넣음 (어차피 검색에 노출될 필요 없음)

### 3. 메타태그 추가

`index.html`의 `<head>`에 검색 엔진이 인식할 수 있는 메타태그들을 추가함.

```html
<!-- SEO Meta Tags -->
<title>BoostAD - 맥락 기반 광고 플랫폼</title>
<meta
  name="description"
  content="광고가 정보가 되는 경험. 쿠키 없이 콘텐츠 기반으로 높은 전환율의 광고를 제공합니다."
/>
<meta
  name="keywords"
  content="개발자 광고, 기술 블로그 광고, 프로그래밍 광고, 개발자 마케팅, RTB, 실시간 입찰"
/>
<meta name="author" content="BoostAD" />
<link rel="canonical" href="https://www.boostad.site" />
```

**각 태그 역할:**
- `title`: 검색 결과에 표시되는 페이지 제목
- `description`: 검색 결과에서 제목 아래 나오는 설명문
- `keywords`: 검색 엔진에게 관련 키워드 전달
- `canonical`: 대표 URL 지정 (www 있는 버전과 없는 버전 중복 방지)

### 4. Open Graph 태그 추가

카카오톡이나 슬랙에 링크 공유하면 미리보기가 뜨는데, 이게 OG 태그 덕분임. 이거 없으면 링크만 덜렁 보임.

```html
<!-- Open Graph / Facebook -->
<meta property="og:type" content="website" />
<meta property="og:url" content="https://www.boostad.site" />
<meta property="og:title" content="BoostAD - 개발자 중심의 광고 플랫폼" />
<meta
  property="og:description"
  content="광고가 정보가 되는 경험. 5분이면 수익 창출을 시작할 수 있습니다."
/>
<meta property="og:image" content="https://www.boostad.site/og-image.png" />
<meta property="og:locale" content="ko_KR" />
<meta property="og:site_name" content="BoostAD" />
```

### 5. Twitter Card 태그 추가

트위터(X)용 미리보기 설정. OG랑 비슷한데 트위터는 자체 태그를 씀.

```html
<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:url" content="https://www.boostad.site" />
<meta name="twitter:title" content="BoostAD - 개발자 중심의 광고 플랫폼" />
<meta
  name="twitter:description"
  content="광고가 정보가 되는 경험. 5분이면 수익 창출을 시작할 수 있습니다."
/>
<meta name="twitter:image" content="https://www.boostad.site/og-image.png" />
```

### 6. 추가 SEO 설정

```html
<!-- Additional SEO -->
<meta name="robots" content="index, follow" />
<meta name="theme-color" content="#3B82F6" />
```

- `robots`: 이 페이지 색인해도 된다고 명시 (robots.txt랑 별개로 페이지 단위 설정)
- `theme-color`: 모바일에서 브라우저 상단바 색상

### 7. 동적 페이지 제목 처리

SPA는 페이지 이동해도 실제로는 같은 HTML이라 `<title>`이 안 바뀜. 브라우저 탭에 계속 같은 제목만 보이는 게 좀 별로라서 훅을 만들어서 해결함.

```typescript
// useDocumentTitle.ts
import { useEffect } from 'react';

const DEFAULT_TITLE = 'BoostAD - 개발자 중심의 광고 플랫폼';

export function useDocumentTitle(title?: string) {
  useEffect(() => {
    const previousTitle = document.title;
    document.title = title ? `${title} | BoostAD` : DEFAULT_TITLE;

    return () => {
      document.title = previousTitle;
    };
  }, [title]);
}
```

**사용 예시:**

```typescript
export function OnboardingSdkGuidePage() {
  useDocumentTitle('SDK 설치 가이드');
  // ...
}
```

이러면 해당 페이지 들어갔을 때 탭에 "SDK 설치 가이드 | BoostAD"로 표시됨.

---

## 적용 결과

SEO 작업하고 며칠 뒤에 구글에서 "BoostAD" 검색하니까 우리 사이트가 바로 나옴.

**변경 전:**
- 구글 검색해도 안 나옴
- 링크 공유하면 URL만 덜렁 보임

**변경 후:**
- 구글 검색 결과 상단에 노출
- 링크 공유하면 제목, 설명, 이미지 미리보기가 예쁘게 나옴

---

## SPA의 SEO 한계

솔직히 React SPA는 SEO에 불리함. CSR이라서 근본적인 한계가 있음.

- 구글봇이 페이지 방문하면 처음에는 빈 HTML만 보임
- JavaScript 실행해야 실제 콘텐츠가 렌더링됨
- 구글은 JS 실행을 지원하긴 하는데, 다른 검색 엔진은 지원 안 할 수도 있음
- 동적으로 바꾸는 OG 태그는 크롤러가 못 읽을 가능성 높음

이번 프로젝트에서는 메인 랜딩 페이지 SEO가 제일 중요했고, `index.html`의 정적 메타태그 + robots.txt + sitemap.xml 조합으로 충분했음.

만약 블로그처럼 각 페이지마다 다른 OG 이미지, 설명이 필요한 서비스라면 Next.js 같은 SSR 프레임워크 써야 함.

---

## 배운 점

- SEO는 나중에 하면 된다고 미루다가 검색에 아예 안 나오는 거 보고 좀 당황함
- robots.txt, sitemap.xml은 구글봇한테 "우리 사이트 구조는 이래" 하고 알려주는 안내서 역할
- 기본적인 것만 해도 검색 노출에 꽤 큰 차이가 있음
- SPA에서 완벽한 SEO 하려면 SSR 도입해야 하지만, 랜딩 페이지 위주면 정적 설정만으로도 충분함

---

## 파일 위치

```
frontend/
├── public/
│   ├── robots.txt      # 크롤러 규칙
│   └── sitemap.xml     # 사이트 구조
├── index.html          # 메타태그
└── src/
    └── 4_shared/
        └── lib/
            └── hooks/
                └── useDocumentTitle.ts  # 동적 제목 훅
```

---

## 참고 자료

- [Google 검색 센터 - 크롤링 및 색인 생성](https://developers.google.com/search/docs/crawling-indexing)
- [Google 검색 센터 - 메타태그](https://developers.google.com/search/docs/crawling-indexing/special-tags)
- [robots.txt 소개](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [사이트맵 알아보기](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
- [Open Graph Protocol](https://ogp.me/)
