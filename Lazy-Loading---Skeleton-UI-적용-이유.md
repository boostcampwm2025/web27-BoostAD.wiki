## 배경

SDK 설치 가이드 페이지(`OnboardingSdkGuidePage`)를 개발하면서, 초기 로딩 시 화면이 비어있는 문제가 발생함. 사용자 입장에서 "페이지가 안 뜨나?" 하는 불안감을 줄 수 있어서 이 부분을 개선하고 싶었음.

---

## 문제 상황

### 1. 번들 사이즈 증가

SDK 가이드 페이지는 `react-syntax-highlighter` 라이브러리를 사용해서 코드 스니펫을 예쁘게 보여줌. 근데 이 라이브러리가 생각보다 무거움. 모든 페이지에서 이걸 한 번에 로드하면 초기 번들이 커지는 문제가 있었음.

### 2. API 호출 대기 시간

페이지 진입 시 `useBlogKey()` 훅으로 블로그 키를 가져오는데, 이 API 응답이 올 때까지 화면에 아무것도 안 보임. 네트워크 상태가 안 좋으면 사용자는 그냥 빈 화면만 보게 됨.

### 3. UX 저하

빈 화면 → 갑자기 전체 콘텐츠가 뿅 하고 나타남. 이런 깜빡임은 사용자 경험을 떨어뜨림.

---

## 해결 방법

### React.lazy + Suspense 조합

```tsx
// RouterProvider.tsx

const OnboardingSdkGuidePage = lazy(() =>
  import('@pages/onboardingSdkGuide').then((m) => ({
    default: m.OnboardingSdkGuidePage,
  }))
);

// 라우트 설정
{
  path: 'sdk-guide',
  element: (
    <Suspense fallback={<OnboardingSdkGuidePageSkeleton />}>
      <OnboardingSdkGuidePage />
    </Suspense>
  ),
}
```

**왜 이렇게 했나?**

- `lazy()`: 해당 페이지를 별도 청크로 분리함. 사용자가 이 페이지에 접근할 때만 코드를 다운로드함
- `Suspense`: 컴포넌트가 로드되는 동안 fallback UI를 보여줌
- 결과적으로 초기 번들 사이즈가 줄어들고, 로딩 중에도 뭔가 보여줄 수 있게 됨

### Skeleton UI 구현

실제 페이지 레이아웃을 그대로 따라한 Skeleton 컴포넌트를 만듦.

```tsx
// OnboardingSdkGuidePageSkeleton.tsx

export function OnboardingSdkGuidePageSkeleton() {
  return (
    <div className="flex flex-col items-center gap-8 px-8 py-6 bg-gray-50">
      {/* 헤더 영역 */}
      <div className="flex flex-col items-center gap-2 animate-pulse">
        <div className="w-12 h-12 bg-gray-200 rounded-full" />
        <div className="w-48 h-8 bg-gray-200 rounded" />
        <div className="w-64 h-4 bg-gray-200 rounded" />
      </div>

      {/* 코드 스니펫 영역 */}
      <div className="flex flex-col items-center gap-2">
        <div className="flex flex-col gap-1 p-4 rounded-xl min-w-150 bg-gray-300 animate-pulse">
          <div className="flex flex-row justify-between mb-1">
            <div className="w-32 h-3 bg-gray-200 rounded" />
            <div className="w-20 h-6 bg-gray-200 rounded" />
          </div>
          <div className="w-full h-16 bg-gray-200 rounded" />
        </div>
      </div>

      {/* 설치 가이드 목록 */}
      <div className="flex flex-col min-w-150 gap-4">
        {[1, 2, 3].map((i) => (
          <div
            key={i}
            className="flex flex-row justify-between bg-gray-200 rounded-xl p-4 animate-pulse"
          >
            <div className="flex flex-col gap-2 flex-1">
              <div className="w-24 h-4 bg-gray-300 rounded" />
              <div className="w-48 h-5 bg-gray-300 rounded" />
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

**핵심 포인트:**

- `animate-pulse`: Tailwind 내장 애니메이션. 회색 박스가 깜빡거리면서 "로딩 중"임을 알려줌
- 실제 컴포넌트와 같은 크기/위치: 로딩이 끝나고 실제 콘텐츠가 나타날 때 레이아웃 점프가 없음
- 라이브러리 없이 순수 Tailwind로 구현: 추가 의존성 없음

---

## 이중 Skeleton 처리

사실 이 페이지는 Skeleton이 두 군데서 사용됨:

### 1. 코드 분할 로딩 시 (Suspense fallback)

```tsx
<Suspense fallback={<OnboardingSdkGuidePageSkeleton />}>
  <OnboardingSdkGuidePage />
</Suspense>
```

페이지 JS 파일을 다운로드하는 동안 보여줌.

### 2. API 데이터 로딩 시 (페이지 내부)

```tsx
// OnboardingSdkGuidePage.tsx
const { data, isPending } = useBlogKey();

if (isPending) {
  return <OnboardingSdkGuidePageSkeleton />;
}
```

페이지 코드는 로드됐지만, API 응답을 기다리는 동안 보여줌.

**같은 Skeleton을 재사용**해서 사용자 입장에선 끊김 없이 자연스러운 로딩 경험을 제공함.

---

## 결과

### Before
```
[빈 화면] → (2~3초) → [전체 콘텐츠 뿅]
```

### After
```
[Skeleton] → [실제 콘텐츠로 자연스럽게 전환]
```

### 개선 효과

| 항목 | 개선 내용 |
|------|----------|
| 초기 번들 | SDK 가이드 페이지가 별도 청크로 분리되어 메인 번들 사이즈 감소 |
| 체감 속도 | Skeleton이 즉시 보여서 "로딩 중"임을 인지할 수 있음 |
| 레이아웃 안정성 | Skeleton과 실제 UI가 같은 구조라서 깜빡임 없음 |

---

## 배운 점

1. **lazy + Suspense는 생각보다 적용이 쉬움**
   - 처음엔 복잡할 줄 알았는데, 그냥 `lazy()`로 감싸고 `Suspense`로 fallback 주면 끝

2. **Skeleton은 실제 레이아웃을 따라가야 함**
   - 대충 로딩 스피너 하나 띄우는 것보다, 실제 UI 모양을 본뜬 Skeleton이 훨씬 좋은 UX를 제공함
   - 콘텐츠가 나타날 때 "점프"하는 느낌이 없어짐

3. **Tailwind animate-pulse만으로 충분함**
   - Skeleton 라이브러리 따로 안 써도 됨. `bg-gray-200 animate-pulse`면 끝

4. **이중 로딩 상태 고려**
   - 코드 분할 로딩 + API 데이터 로딩, 두 단계가 있다는 걸 인지하고 둘 다 처리해야 함

---

## 아쉬운 점

- 현재는 SDK 가이드 페이지만 적용함. 다른 무거운 페이지들도 점진적으로 적용하면 좋을 듯
- Skeleton 컴포넌트가 실제 페이지와 구조가 같다 보니, 페이지 레이아웃이 바뀌면 Skeleton도 같이 수정해야 함 (유지보수 비용)

---

## 파일 구조

```
frontend/src/
├── 1_app/providers/
│   └── RouterProvider.tsx          # lazy + Suspense 적용
│
└── 2_pages/onboardingSdkGuide/
    ├── index.ts
    └── ui/
        ├── OnboardingSdkGuidePage.tsx        # 실제 페이지
        └── OnboardingSdkGuidePageSkeleton.tsx # Skeleton UI
```

---

## 참고

- [React 공식 문서 - Code Splitting](https://react.dev/reference/react/lazy)
- [Tailwind CSS - Animation](https://tailwindcss.com/docs/animation)
