> BoostAD 프로젝트에서 사용자 피드백을 위한 Toast 알림 시스템을 **외부 라이브러리 없이 직접 구현**한 과정과 의사 결정 배경을 정리한 문서.

## 1. 문제 정의

### 요구사항

프로젝트에서 다음과 같은 상황에 사용자에게 즉각적인 피드백이 필요함:

- **결제 완료/실패** 알림
- **코드 복사** 성공/실패 알림
- **캠페인 상태 변경** 알림
- **API 에러** 알림

### 필요한 기능

| 기능        | 설명                                            |
| ----------- | ----------------------------------------------- |
| 전역 접근성 | 앱 어디서든 Toast를 호출할 수 있어야 함         |
| 타입 구분   | success, error, info 등 상태별 스타일 구분 포함 |
| 자동 사라짐 | 일정 시간 후 자동으로 닫힘                      |
| 중앙 표시   | 화면 중앙에 눈에 띄게 표시                      |

---

## 2. 기술 선택: 왜 직접 구현했는가?

### 검토한 대안들 
| 라이브러리          | 장점                   | 단점                                             |
| ------------------- | ---------------------- | ------------------------------------------------ |
| **react-toastify**  | 풍부한 기능, 쉬운 사용 | 번들 사이즈 증가 (~40KB), 커스터마이징 제한 발생 |
| **react-hot-toast** | 경량 (~5KB), 좋은 DX   | 추가 의존성, 스타일 오버라이드 필요              |
| **sonner**          | 모던한 디자인, 가벼움  | Tailwind와 스타일 충돌 가능성 존재               |

### 직접 구현을 선택한 이유

#### 1. 요구사항의 단순함

```
필요한 것:
✅ 메시지 표시
✅ 3가지 타입 (success, error, info)
✅ 3초 후 자동 닫힘
✅ 중앙 표시

필요 없는 것:
❌ 드래그로 닫기
❌ 다중 Toast 스택
❌ 프로그레스 바
❌ 커스텀 아이콘
❌ 위치 설정 (top-right, bottom-left 등)
```

#### 2. 번들 사이즈 최적화

```
react-toastify: ~40KB (gzipped ~12KB)
직접 구현:      ~2KB (Context + Component + Hook)

→ 약 95% 용량 절감
```

#### 3. Tailwind CSS와의 완벽한 통합

외부 라이브러리는 자체 CSS를 포함하고 있어 Tailwind와 스타일 충돌이 발생할 수 있음. 직접 구현하면 프로젝트의 디자인 시스템과 100% 일관성을 유지할 수 있음.

#### 4. 학습 및 이해도

React Context API와 Provider 패턴을 직접 구현하며 상태 관리의 핵심 개념을 깊이 이해할 수 있음.

---

## 3. 아키텍처 설계

### Provider 패턴 선택 이유

Toast는 앱 전역에서 호출되어야 하므로, **전역 상태 관리**가 필요함.

#### 고려한 방식들

| 방식            | 장점               | 단점                           |
| --------------- | ------------------ | ------------------------------ |
| Props Drilling  | 단순함             | 깊은 컴포넌트에서 사용 불가    |
| Zustand         | 간편한 전역 상태   | Toast 하나에 store 추가는 과함 |
| **Context API** | React 내장, 가벼움 | Provider 필요                  |

**Context API**를 선택한 이유:

- Toast 상태는 단순함 (message, type)
- React 내장 기능으로 추가 의존성 없음
- Provider 패턴으로 관심사 분리 가능

### 파일 구조 (FSD 아키텍처)

```
frontend/src/
├── 1_app/
│   └── providers/
│       └── ToastProvider.tsx      # Provider 컴포넌트 (상태 관리)
│
└── 4_shared/
    ├── ui/
    │   └── Toast/
    │       ├── Toast.tsx          # UI 컴포넌트 (표시 담당)
    │       └── index.ts
    │
    └── lib/
        └── toast/
            ├── toastContext.ts    # Context 정의
            ├── useToast.ts        # 커스텀 Hook
            └── index.ts
```

### 설계 원칙: 관심사 분리

```
┌─────────────────────────────────────────────────────────┐
│                    ToastProvider                         │
│  (상태 관리: toast 데이터, showToast, handleClose 포함)   │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    ToastContext                          │
│  (전역 접근: showToast 함수 제공)                         │
└─────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌─────────────────────────┐       ┌─────────────────────┐
│        useToast         │       │        Toast        │
│    (Hook: 소비자용)      │       │   (UI: 렌더링 담당)  │
└─────────────────────────┘       └─────────────────────┘
```

---

## 4. 구현 상세

### 4.1 Context 정의 (`toastContext.ts`)

```typescript
import { createContext } from 'react';
import type { ToastType } from '@shared/ui/Toast';

export interface ToastContextType {
  showToast: (message: string, type: ToastType) => void;
}

export const ToastContext = createContext<ToastContextType | undefined>(
  undefined
);
```

**포인트:**

- `undefined`를 기본값으로 설정하여 Provider 외부 사용 시 에러 감지 가능
- 인터페이스를 통해 타입 안전성 확보

### 4.2 Provider 컴포넌트 (`ToastProvider.tsx`)

```typescript
import { useState, useCallback } from 'react';
import type { ReactNode } from 'react';
import { Toast } from '@shared/ui/Toast';
import type { ToastType } from '@shared/ui/Toast';
import { ToastContext } from '@shared/lib/toast';

export function ToastProvider({ children }: { children: ReactNode }) {
  const [toast, setToast] = useState<{
    message: string;
    type: ToastType;
  } | null>(null);

  const showToast = useCallback((message: string, type: ToastType) => {
    setToast({ message, type });
  }, []);

  const handleClose = useCallback(() => {
    setToast(null);
  }, []);

  return (
    <ToastContext.Provider value={{ showToast }}>
      {children}
      {toast && (
        <Toast
          message={toast.message}
          type={toast.type}
          onClose={handleClose}
        />
      )}
    </ToastContext.Provider>
  );
}
```

**포인트:**

- `useCallback`으로 불필요한 리렌더링 방지
- Toast 컴포넌트는 `children` 외부에 렌더링하여 z-index 관리 용이
- `null` 체크로 조건부 렌더링 포함

### 4.3 Toast UI 컴포넌트 (`Toast.tsx`)

```typescript
import { useEffect } from 'react';

export type ToastType = 'success' | 'error' | 'info';

interface ToastProps {
  message: string;
  type: ToastType;
  onClose: () => void;
  duration?: number;
}

export function Toast({ message, type, onClose, duration = 3000 }: ToastProps) {
  useEffect(() => {
    const timer = setTimeout(() => {
      onClose();
    }, duration);

    return () => clearTimeout(timer);
  }, [duration, onClose]);

  const bgColor = {
    success: 'bg-green-500/70',
    error: 'bg-red-700/70',
    info: 'bg-blue-500/70',
  }[type];

  return (
    <div className="fixed inset-0 flex items-center justify-center z-50 pointer-events-none">
      <div
        className={`${bgColor} text-white px-6 py-4 rounded-lg shadow-lg backdrop-blur-sm pointer-events-auto`}
      >
        <p className="text-sm font-medium">{message}</p>
      </div>
    </div>
  );
}
```

**포인트:**

- `useEffect` cleanup으로 메모리 누수 방지
- `pointer-events-none/auto`로 배경 클릭은 통과, Toast만 클릭 가능
- `backdrop-blur-sm`으로 모던한 글래스모피즘 효과 포함
- 타입별 색상을 객체 매핑으로 간결하게 처리

### 4.4 커스텀 Hook (`useToast.ts`)

```typescript
import { useContext } from 'react';
import { ToastContext } from './toastContext';

export function useToast() {
  const context = useContext(ToastContext);
  if (!context) {
    throw new Error('ToastProvider를 찾을 수 없습니다');
  }
  return context;
}
```

**포인트:**

- Provider 외부 사용 시 명확한 에러 메시지 제공
- 타입 가드를 통해 `undefined` 제거

---

## 5. 사용 예시

### 기본 사용법

```typescript
import { useToast } from '@shared/lib/toast';

function MyComponent() {
  const { showToast } = useToast();

  const handleClick = () => {
    showToast('작업이 완료되었습니다', 'success');
  };

  return <button onClick={handleClick}>완료</button>;
}
```

### 실제 프로젝트 사용 사례

#### 1. 코드 복사 피드백 (`SdkCodeSnippet.tsx`)

```typescript
const handleCopy = async () => {
  try {
    await navigator.clipboard.writeText(codeSnippet);
    showToast('코드가 복사되었습니다', 'success');
  } catch {
    showToast('복사에 실패했습니다', 'error');
  }
};
```

#### 2. 결제 완료 알림 (`PaymentSuccessPage.tsx`)

```typescript
// 성공 시
showToast(`${Number(amount).toLocaleString()}원 충전 완료!`, 'success');

// 실패 시
showToast(message, 'error');
```

---

## 6. 회고 및 배운 점

### 잘한 점

1. **YAGNI 원칙 적용**
   - "You Aren't Gonna Need It" - 필요하지 않은 기능은 구현하지 않음
   - 다중 Toast 스택, 드래그 닫기 등 불필요한 기능 배제

2. **관심사 분리**
   - Context(상태) / Provider(로직) / Component(UI) / Hook(인터페이스) 분리
   - FSD 아키텍처와 자연스럽게 통합

3. **타입 안전성**
   - TypeScript를 활용한 엄격한 타입 정의 포함
   - Provider 누락 시 런타임 에러 대신 명확한 메시지 제공

### 아쉬운 점 및 개선 가능한 부분

1. **다중 Toast 미지원**
   - 현재 구조는 하나의 Toast만 표시 가능
   - 여러 알림이 동시에 필요한 경우 확장 필요

2. **접근성(a11y) 미흡**
   - `role="alert"`, `aria-live` 속성 추가 필요
   - 스크린 리더 사용자를 위한 개선 여지 존재

### 배운 점

> "라이브러리를 무조건 사용하는 것보다, 요구사항을 정확히 파악하고 적절한 수준의 구현을 선택하는 것이 중요함."

- React Context API의 동작 원리와 Provider 패턴 이해
- 전역 상태와 UI 컴포넌트의 분리 설계
- 번들 사이즈와 개발 생산성 사이의 트레이드오프 고려

---

## 참고 자료

- [React Context API 공식 문서](https://react.dev/reference/react/createContext)
- [Patterns.dev - Provider Pattern](https://www.patterns.dev/posts/provider-pattern)
