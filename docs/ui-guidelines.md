# DevToolkit UI/UX 가이드라인

> Tailwind CSS 기반 디자인 시스템

## 디자인 원칙

### 1. 개발자 친화적
- 정보 밀도 높게 유지
- 키보드 네비게이션 지원
- 다크 모드 기본

### 2. 일관성
- 동일한 액션은 동일한 UI
- 예측 가능한 인터랙션
- 통일된 아이콘 시스템

### 3. 효율성
- 최소한의 클릭
- 빠른 로딩
- 즉각적인 피드백

---

## 컴포넌트 라이브러리 선택

### 권장: Tailwind CSS + DaisyUI

**이유:**
- 빠른 프로토타이핑
- 다크 모드 기본 지원
- 커스터마이징 용이
- 번들 크기 작음

**설치:**
```bash
npm install -D tailwindcss daisyui
```

**tailwind.config.js:**
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [require("daisyui")],
  daisyui: {
    themes: ["dark", "light"],
    darkTheme: "dark",
  },
}
```

### 대안: Flowbite React

더 많은 컴포넌트가 필요한 경우

```bash
npm install flowbite flowbite-react
```

---

## 색상 시스템

### 다크 테마 (기본)

```css
:root {
  --color-bg-primary: #0d1117;      /* 메인 배경 */
  --color-bg-secondary: #161b22;    /* 카드, 사이드바 */
  --color-bg-tertiary: #21262d;     /* 호버, 선택 */

  --color-text-primary: #f0f6fc;    /* 주요 텍스트 */
  --color-text-secondary: #8b949e;  /* 보조 텍스트 */
  --color-text-muted: #6e7681;      /* 비활성 텍스트 */

  --color-border: #30363d;          /* 테두리 */
  --color-border-muted: #21262d;    /* 약한 테두리 */

  --color-accent: #58a6ff;          /* 강조 (링크, 버튼) */
  --color-success: #3fb950;         /* 성공 */
  --color-warning: #d29922;         /* 경고 */
  --color-error: #f85149;           /* 에러 */
}
```

### 라이트 테마

```css
[data-theme="light"] {
  --color-bg-primary: #ffffff;
  --color-bg-secondary: #f6f8fa;
  --color-bg-tertiary: #eaeef2;

  --color-text-primary: #1f2328;
  --color-text-secondary: #656d76;
  --color-text-muted: #8c959f;

  --color-border: #d0d7de;
  --color-border-muted: #eaeef2;
}
```

### Tailwind 커스텀 색상

```javascript
// tailwind.config.js
theme: {
  extend: {
    colors: {
      'bg-primary': 'var(--color-bg-primary)',
      'bg-secondary': 'var(--color-bg-secondary)',
      'bg-tertiary': 'var(--color-bg-tertiary)',
      'text-primary': 'var(--color-text-primary)',
      'text-secondary': 'var(--color-text-secondary)',
    }
  }
}
```

---

## 타이포그래피

### 폰트

```css
:root {
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans",
    Helvetica, Arial, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas,
    "Liberation Mono", monospace;
}
```

### 크기

| 이름 | 크기 | 용도 |
|------|------|------|
| xs | 12px | 라벨, 힌트 |
| sm | 14px | 본문, 테이블 |
| base | 16px | 제목, 버튼 |
| lg | 18px | 섹션 제목 |
| xl | 20px | 페이지 제목 |
| 2xl | 24px | 대제목 |

```jsx
<h1 className="text-2xl font-bold">페이지 제목</h1>
<h2 className="text-lg font-semibold">섹션 제목</h2>
<p className="text-sm text-text-secondary">본문 텍스트</p>
<span className="text-xs text-text-muted">힌트 텍스트</span>
```

---

## 간격 시스템

Tailwind 기본 간격 사용 (4px 단위)

| 클래스 | 값 | 용도 |
|--------|-----|------|
| p-1, m-1 | 4px | 아이콘 내부 |
| p-2, m-2 | 8px | 버튼 내부, 인라인 요소 간격 |
| p-3, m-3 | 12px | 카드 내부 |
| p-4, m-4 | 16px | 섹션 간격 |
| p-6, m-6 | 24px | 큰 섹션 간격 |
| p-8, m-8 | 32px | 페이지 패딩 |

---

## 레이아웃

### 메인 레이아웃

```
┌─────────────────────────────────────────────────────────┐
│  Header (선택, 48px)                                     │
├──────────┬──────────────────────────────────────────────┤
│          │                                               │
│ Sidebar  │              Main Content                     │
│ (64px)   │                                               │
│          │                                               │
│          │                                               │
│          │                                               │
│──────────│                                               │
│ Settings │                                               │
└──────────┴──────────────────────────────────────────────┘
```

**구현:**
```jsx
// src/App.tsx
function App() {
  return (
    <div className="flex h-screen bg-bg-primary">
      {/* Sidebar */}
      <aside className="w-16 bg-bg-secondary border-r border-border flex flex-col">
        <Sidebar />
      </aside>

      {/* Main Content */}
      <main className="flex-1 overflow-auto p-6">
        <Outlet />
      </main>
    </div>
  );
}
```

### Sidebar 컴포넌트

```jsx
// src/components/layout/Sidebar.tsx
import { Home, Network, Globe, FileKey, Container, Settings } from 'lucide-react';
import { NavLink } from 'react-router-dom';

const navItems = [
  { icon: Network, label: 'Ports', path: '/ports' },
  { icon: Globe, label: 'Hosts', path: '/hosts' },
  { icon: FileKey, label: 'Env', path: '/env' },
  { icon: Container, label: 'Docker', path: '/docker' },
];

export function Sidebar() {
  return (
    <>
      <nav className="flex-1 py-4">
        {navItems.map((item) => (
          <NavLink
            key={item.path}
            to={item.path}
            className={({ isActive }) =>
              `flex items-center justify-center h-12 mx-2 rounded-lg
               transition-colors
               ${isActive
                 ? 'bg-bg-tertiary text-accent'
                 : 'text-text-secondary hover:bg-bg-tertiary hover:text-text-primary'
               }`
            }
            title={item.label}
          >
            <item.icon className="w-5 h-5" />
          </NavLink>
        ))}
      </nav>

      {/* Settings at bottom */}
      <div className="py-4 border-t border-border">
        <NavLink
          to="/settings"
          className="flex items-center justify-center h-12 mx-2 rounded-lg
                     text-text-secondary hover:bg-bg-tertiary hover:text-text-primary"
          title="Settings"
        >
          <Settings className="w-5 h-5" />
        </NavLink>
      </div>
    </>
  );
}
```

---

## 공통 컴포넌트

### Button

```jsx
// src/components/common/Button.tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
}

const variants = {
  primary: 'bg-accent text-white hover:bg-accent/90',
  secondary: 'bg-bg-tertiary text-text-primary hover:bg-bg-tertiary/80',
  danger: 'bg-error text-white hover:bg-error/90',
  ghost: 'text-text-secondary hover:bg-bg-tertiary hover:text-text-primary',
};

const sizes = {
  sm: 'px-2 py-1 text-xs',
  md: 'px-3 py-1.5 text-sm',
  lg: 'px-4 py-2 text-base',
};

export function Button({
  variant = 'primary',
  size = 'md',
  loading = false,
  children,
  onClick,
  disabled,
}: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled || loading}
      className={`
        inline-flex items-center justify-center gap-2
        rounded-md font-medium
        transition-colors
        disabled:opacity-50 disabled:cursor-not-allowed
        ${variants[variant]}
        ${sizes[size]}
      `}
    >
      {loading && <Spinner className="w-4 h-4" />}
      {children}
    </button>
  );
}
```

### Table

```jsx
// src/components/common/Table.tsx
interface Column<T> {
  key: keyof T | string;
  header: string;
  width?: string;
  render?: (item: T) => React.ReactNode;
}

interface TableProps<T> {
  columns: Column<T>[];
  data: T[];
  loading?: boolean;
  emptyMessage?: string;
}

export function Table<T extends { id: string }>({
  columns,
  data,
  loading,
  emptyMessage = 'No data',
}: TableProps<T>) {
  if (loading) {
    return <TableSkeleton columns={columns.length} />;
  }

  return (
    <div className="overflow-x-auto rounded-lg border border-border">
      <table className="w-full text-sm">
        <thead className="bg-bg-secondary">
          <tr>
            {columns.map((col) => (
              <th
                key={String(col.key)}
                className="px-4 py-3 text-left font-medium text-text-secondary"
                style={{ width: col.width }}
              >
                {col.header}
              </th>
            ))}
          </tr>
        </thead>
        <tbody className="divide-y divide-border">
          {data.length === 0 ? (
            <tr>
              <td
                colSpan={columns.length}
                className="px-4 py-8 text-center text-text-muted"
              >
                {emptyMessage}
              </td>
            </tr>
          ) : (
            data.map((item) => (
              <tr key={item.id} className="hover:bg-bg-tertiary transition-colors">
                {columns.map((col) => (
                  <td key={String(col.key)} className="px-4 py-3">
                    {col.render
                      ? col.render(item)
                      : String(item[col.key as keyof T] ?? '')}
                  </td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  );
}
```

### Badge / Status

```jsx
// src/components/common/Badge.tsx
interface BadgeProps {
  variant: 'success' | 'warning' | 'error' | 'info' | 'default';
  children: React.ReactNode;
}

const variants = {
  success: 'bg-success/20 text-success',
  warning: 'bg-warning/20 text-warning',
  error: 'bg-error/20 text-error',
  info: 'bg-accent/20 text-accent',
  default: 'bg-bg-tertiary text-text-secondary',
};

export function Badge({ variant, children }: BadgeProps) {
  return (
    <span className={`px-2 py-0.5 rounded-full text-xs font-medium ${variants[variant]}`}>
      {children}
    </span>
  );
}

// 사용 예시
<Badge variant="success">Running</Badge>
<Badge variant="error">Stopped</Badge>
```

### Toast / Notification

```jsx
// src/components/common/Toast.tsx
import { create } from 'zustand';

interface Toast {
  id: string;
  message: string;
  type: 'success' | 'error' | 'info' | 'warning';
}

interface ToastStore {
  toasts: Toast[];
  addToast: (toast: Omit<Toast, 'id'>) => void;
  removeToast: (id: string) => void;
}

export const useToastStore = create<ToastStore>((set) => ({
  toasts: [],
  addToast: (toast) =>
    set((state) => ({
      toasts: [...state.toasts, { ...toast, id: crypto.randomUUID() }],
    })),
  removeToast: (id) =>
    set((state) => ({
      toasts: state.toasts.filter((t) => t.id !== id),
    })),
}));

// Toast 컴포넌트
export function ToastContainer() {
  const { toasts, removeToast } = useToastStore();

  return (
    <div className="fixed bottom-4 right-4 flex flex-col gap-2 z-50">
      {toasts.map((toast) => (
        <div
          key={toast.id}
          className={`
            px-4 py-3 rounded-lg shadow-lg
            flex items-center gap-3
            animate-slide-in
            ${toast.type === 'success' && 'bg-success text-white'}
            ${toast.type === 'error' && 'bg-error text-white'}
            ${toast.type === 'warning' && 'bg-warning text-white'}
            ${toast.type === 'info' && 'bg-accent text-white'}
          `}
        >
          <span>{toast.message}</span>
          <button onClick={() => removeToast(toast.id)}>
            <X className="w-4 h-4" />
          </button>
        </div>
      ))}
    </div>
  );
}
```

---

## 아이콘 시스템

### Lucide React 사용

```bash
npm install lucide-react
```

**주요 아이콘:**

| 용도 | 아이콘 | 컴포넌트 |
|------|--------|---------|
| 포트 | Network | `<Network />` |
| Hosts | Globe | `<Globe />` |
| Env | FileKey | `<FileKey />` |
| Docker | Container | `<Container />` |
| 설정 | Settings | `<Settings />` |
| 새로고침 | RefreshCw | `<RefreshCw />` |
| 삭제 | Trash2 | `<Trash2 />` |
| 추가 | Plus | `<Plus />` |
| 검색 | Search | `<Search />` |
| 닫기 | X | `<X />` |
| 체크 | Check | `<Check />` |
| 경고 | AlertTriangle | `<AlertTriangle />` |
| 정보 | Info | `<Info />` |

**사용 예시:**
```jsx
import { Network, RefreshCw } from 'lucide-react';

<Network className="w-5 h-5 text-text-secondary" />
<RefreshCw className="w-4 h-4 animate-spin" />
```

---

## 상태 표시

### Loading

```jsx
// 스피너
<div className="animate-spin rounded-full h-8 w-8 border-2 border-accent border-t-transparent" />

// 스켈레톤
<div className="animate-pulse bg-bg-tertiary rounded h-4 w-32" />
```

### Empty State

```jsx
function EmptyState({ icon: Icon, title, description, action }) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <Icon className="w-12 h-12 text-text-muted mb-4" />
      <h3 className="text-lg font-medium text-text-primary mb-1">{title}</h3>
      <p className="text-sm text-text-secondary mb-4">{description}</p>
      {action}
    </div>
  );
}

// 사용
<EmptyState
  icon={Container}
  title="No containers found"
  description="Start a container to see it here"
  action={<Button>Start Docker</Button>}
/>
```

### Error State

```jsx
function ErrorState({ message, onRetry }) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <AlertTriangle className="w-12 h-12 text-error mb-4" />
      <h3 className="text-lg font-medium text-text-primary mb-1">Error</h3>
      <p className="text-sm text-text-secondary mb-4">{message}</p>
      <Button variant="secondary" onClick={onRetry}>
        <RefreshCw className="w-4 h-4 mr-2" />
        Retry
      </Button>
    </div>
  );
}
```

---

## 다크/라이트 모드 전환

### 테마 스토어

```typescript
// src/stores/themeStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface ThemeStore {
  theme: 'dark' | 'light' | 'system';
  setTheme: (theme: 'dark' | 'light' | 'system') => void;
}

export const useThemeStore = create<ThemeStore>()(
  persist(
    (set) => ({
      theme: 'dark',
      setTheme: (theme) => set({ theme }),
    }),
    { name: 'theme-store' }
  )
);
```

### 테마 적용

```typescript
// src/hooks/useTheme.ts
import { useEffect } from 'react';
import { useThemeStore } from '../stores/themeStore';

export function useTheme() {
  const { theme } = useThemeStore();

  useEffect(() => {
    const root = document.documentElement;

    if (theme === 'system') {
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      root.setAttribute('data-theme', prefersDark ? 'dark' : 'light');
    } else {
      root.setAttribute('data-theme', theme);
    }
  }, [theme]);
}
```

---

## 페이지별 와이어프레임

### Port Manager

```
┌──────────────────────────────────────────────────────┐
│  Port Manager                      [🔄] [🔍 Filter]  │
├──────────────────────────────────────────────────────┤
│ ┌─────┬──────┬────────────┬──────────┬────────────┐ │
│ │Port │ PID  │ Process    │ State    │ Action     │ │
│ ├─────┼──────┼────────────┼──────────┼────────────┤ │
│ │3000 │ 1234 │ node       │ LISTENING│ [Kill]     │ │
│ │8080 │ 5678 │ java       │ LISTENING│ [Kill]     │ │
│ │5432 │ 9012 │ postgres   │ LISTENING│ [Kill]     │ │
│ └─────┴──────┴────────────┴──────────┴────────────┘ │
│                                                      │
│ Total: 3 ports in use                                │
└──────────────────────────────────────────────────────┘
```

### Docker Dashboard

```
┌──────────────────────────────────────────────────────┐
│  Docker Dashboard           [🟢 Connected] [🔄]     │
├──────────────────────────────────────────────────────┤
│ Containers (3)                                       │
│ ┌────────────────────────────────────────────────┐  │
│ │ 📦 postgres:15      🟢 Running   5432:5432     │  │
│ │    [Stop] [Restart] [Logs]                     │  │
│ ├────────────────────────────────────────────────┤  │
│ │ 📦 redis:7          🟢 Running   6379:6379     │  │
│ │    [Stop] [Restart] [Logs]                     │  │
│ ├────────────────────────────────────────────────┤  │
│ │ 📦 my-app           🔴 Stopped   -             │  │
│ │    [Start] [Remove] [Logs]                     │  │
│ └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

---

## 반응형 고려사항

데스크톱 앱이지만 창 크기 조절 지원:

```jsx
// 최소 창 크기: 800x600
// tauri.conf.json
{
  "windows": [{
    "minWidth": 800,
    "minHeight": 600,
    "width": 1200,
    "height": 800
  }]
}

// 컴포넌트에서
<div className="min-w-[800px]">
  {/* 콘텐츠 */}
</div>
```

---

## 애니메이션

```css
/* src/index.css */
@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateX(100%);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

.animate-slide-in {
  animation: slide-in 0.3s ease-out;
}

.animate-fade-in {
  animation: fade-in 0.2s ease-out;
}
```

---

## 참고 자료

- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [DaisyUI Components](https://daisyui.com/components/)
- [Lucide Icons](https://lucide.dev/icons/)
- [DevToys UI](https://devtoys.app/) - UI 참고
