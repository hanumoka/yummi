# DevToolkit 테스트 전략

> Rust 백엔드 & React 프론트엔드 테스트 가이드

## 테스트 개요

### 테스트 피라미드

```
         /\
        /  \       E2E Tests (10%)
       /────\      - WebDriver
      /      \     - 전체 앱 테스트
     /────────\
    /          \   Integration Tests (20%)
   /────────────\  - Tauri Commands
  /              \ - API 통합
 /────────────────\
/                  \ Unit Tests (70%)
/──────────────────\ - Rust 함수
                     - React 컴포넌트
```

### 테스트 도구

| 영역 | 도구 | 용도 |
|------|------|------|
| Rust Unit | cargo test | 백엔드 유닛 테스트 |
| Frontend Unit | Vitest | 컴포넌트, 유틸리티 테스트 |
| Frontend Component | React Testing Library | 컴포넌트 렌더링 테스트 |
| E2E | WebdriverIO (선택) | 전체 앱 테스트 |
| Mocking | mockall (Rust), vi.mock (Vitest) | 의존성 모킹 |

---

## Rust 백엔드 테스트

### 설정

**Cargo.toml:**
```toml
[dev-dependencies]
mockall = "0.11"
tokio-test = "0.4"
```

### 유닛 테스트 구조

```
src-tauri/src/
├── commands/
│   ├── port.rs
│   └── port_test.rs      # 또는 같은 파일 내 #[cfg(test)]
├── services/
│   ├── port_service.rs
│   └── port_service_test.rs
└── utils/
    ├── parser.rs
    └── parser_test.rs
```

### 유닛 테스트 예시

**services/port_service.rs:**
```rust
pub struct PortService;

impl PortService {
    pub fn parse_netstat_line(line: &str) -> Option<PortInfo> {
        // TCP    0.0.0.0:3000    0.0.0.0:0    LISTENING    1234
        let parts: Vec<&str> = line.split_whitespace().collect();

        if parts.len() < 5 || parts[0] != "TCP" {
            return None;
        }

        let addr_parts: Vec<&str> = parts[1].split(':').collect();
        let port = addr_parts.last()?.parse().ok()?;
        let pid = parts[4].parse().ok()?;

        Some(PortInfo {
            port,
            pid,
            process_name: String::new(),
            protocol: "TCP".to_string(),
            local_address: parts[1].to_string(),
            state: parts[3].to_string(),
        })
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_netstat_line_valid() {
        let line = "  TCP    0.0.0.0:3000           0.0.0.0:0              LISTENING       1234";
        let result = PortService::parse_netstat_line(line);

        assert!(result.is_some());
        let port_info = result.unwrap();
        assert_eq!(port_info.port, 3000);
        assert_eq!(port_info.pid, 1234);
        assert_eq!(port_info.state, "LISTENING");
    }

    #[test]
    fn test_parse_netstat_line_invalid() {
        let line = "  UDP    0.0.0.0:53             *:*";
        let result = PortService::parse_netstat_line(line);
        assert!(result.is_none());
    }

    #[test]
    fn test_parse_netstat_line_empty() {
        let line = "";
        let result = PortService::parse_netstat_line(line);
        assert!(result.is_none());
    }
}
```

### 모킹 (mockall)

**시스템 명령 모킹:**
```rust
use mockall::{automock, predicate::*};

#[automock]
pub trait CommandExecutor {
    fn execute(&self, cmd: &str, args: &[&str]) -> Result<String, String>;
}

pub struct PortService<E: CommandExecutor> {
    executor: E,
}

impl<E: CommandExecutor> PortService<E> {
    pub fn new(executor: E) -> Self {
        Self { executor }
    }

    pub fn get_ports(&self) -> Result<Vec<PortInfo>, String> {
        let output = self.executor.execute("netstat", &["-ano"])?;
        // 파싱 로직
        Ok(vec![])
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_get_ports_with_mock() {
        let mut mock_executor = MockCommandExecutor::new();

        mock_executor
            .expect_execute()
            .with(eq("netstat"), eq(&["-ano"][..]))
            .times(1)
            .returning(|_, _| {
                Ok("  TCP    0.0.0.0:3000           0.0.0.0:0              LISTENING       1234\n".to_string())
            });

        let service = PortService::new(mock_executor);
        let result = service.get_ports();

        assert!(result.is_ok());
    }
}
```

### 비동기 테스트

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_async_function() {
        let result = some_async_function().await;
        assert!(result.is_ok());
    }
}
```

### 테스트 실행

```bash
# 모든 테스트
cargo test --manifest-path src-tauri/Cargo.toml

# 특정 모듈
cargo test --manifest-path src-tauri/Cargo.toml port_service

# 출력 표시
cargo test --manifest-path src-tauri/Cargo.toml -- --nocapture

# 병렬 실행 제한
cargo test --manifest-path src-tauri/Cargo.toml -- --test-threads=1
```

---

## Frontend 테스트

### 설정

**설치:**
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom @testing-library/user-event
```

**vite.config.ts:**
```typescript
/// <reference types="vitest" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
    css: true,
  },
});
```

**src/test/setup.ts:**
```typescript
import '@testing-library/jest-dom';
import { vi } from 'vitest';

// Tauri API 모킹
vi.mock('@tauri-apps/api/core', () => ({
  invoke: vi.fn(),
}));

vi.mock('@tauri-apps/api/event', () => ({
  listen: vi.fn(() => Promise.resolve(() => {})),
  emit: vi.fn(),
}));
```

### 컴포넌트 테스트

**Button 컴포넌트 테스트:**
```typescript
// src/components/common/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { Button } from './Button';

describe('Button', () => {
  it('renders children correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);

    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByText('Click me')).toBeDisabled();
  });

  it('shows loading spinner when loading', () => {
    render(<Button loading>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('applies correct variant styles', () => {
    const { rerender } = render(<Button variant="primary">Button</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-accent');

    rerender(<Button variant="danger">Button</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-error');
  });
});
```

### Hook 테스트

**usePorts Hook 테스트:**
```typescript
// src/pages/PortManager/hooks/usePorts.test.ts
import { renderHook, act, waitFor } from '@testing-library/react';
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { invoke } from '@tauri-apps/api/core';
import { usePorts } from './usePorts';

vi.mock('@tauri-apps/api/core');

describe('usePorts', () => {
  const mockPorts = [
    { port: 3000, pid: 1234, processName: 'node', protocol: 'TCP', state: 'LISTENING' },
    { port: 8080, pid: 5678, processName: 'java', protocol: 'TCP', state: 'LISTENING' },
  ];

  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('fetches ports on mount', async () => {
    vi.mocked(invoke).mockResolvedValue(mockPorts);

    const { result } = renderHook(() => usePorts());

    expect(result.current.loading).toBe(true);

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.ports).toEqual(mockPorts);
    expect(invoke).toHaveBeenCalledWith('get_ports');
  });

  it('handles error correctly', async () => {
    vi.mocked(invoke).mockRejectedValue({ message: 'Failed to fetch' });

    const { result } = renderHook(() => usePorts());

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.error).toBe('Failed to fetch');
    expect(result.current.ports).toEqual([]);
  });

  it('refreshes ports when refresh is called', async () => {
    vi.mocked(invoke).mockResolvedValue(mockPorts);

    const { result } = renderHook(() => usePorts());

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    await act(async () => {
      await result.current.refresh();
    });

    expect(invoke).toHaveBeenCalledTimes(2);
  });
});
```

### Tauri API 모킹

```typescript
// src/test/mocks/tauri.ts
import { vi } from 'vitest';

export const mockInvoke = vi.fn();

export function setupTauriMocks() {
  vi.mock('@tauri-apps/api/core', () => ({
    invoke: mockInvoke,
  }));
}

export function mockGetPorts(ports: PortInfo[]) {
  mockInvoke.mockImplementation((cmd: string) => {
    if (cmd === 'get_ports') {
      return Promise.resolve(ports);
    }
    return Promise.reject(new Error(`Unknown command: ${cmd}`));
  });
}

// 테스트에서 사용
import { mockInvoke, mockGetPorts } from '../test/mocks/tauri';

beforeEach(() => {
  mockInvoke.mockClear();
});

it('displays ports', async () => {
  mockGetPorts([
    { port: 3000, pid: 1234, processName: 'node' },
  ]);

  render(<PortManager />);

  await waitFor(() => {
    expect(screen.getByText('3000')).toBeInTheDocument();
  });
});
```

### 스냅샷 테스트

```typescript
import { render } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { PortTable } from './PortTable';

describe('PortTable Snapshot', () => {
  it('matches snapshot', () => {
    const ports = [
      { id: '1', port: 3000, pid: 1234, processName: 'node', state: 'LISTENING' },
    ];

    const { container } = render(<PortTable ports={ports} />);
    expect(container).toMatchSnapshot();
  });
});
```

### 테스트 실행

```bash
# 모든 테스트
npm run test

# Watch 모드
npm run test -- --watch

# 커버리지
npm run test -- --coverage

# 특정 파일
npm run test -- Button.test.tsx

# UI 모드
npm run test -- --ui
```

**package.json:**
```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:ui": "vitest --ui"
  }
}
```

---

## 통합 테스트

### Tauri 통합 테스트

**Rust 측 설정:**
```toml
# Cargo.toml
[features]
test = ["tauri/test"]

[dev-dependencies]
tauri = { version = "2", features = ["test"] }
```

**통합 테스트:**
```rust
// src-tauri/tests/integration_test.rs
#[cfg(test)]
mod tests {
    use tauri::test::{mock_builder, MockRuntime};

    #[test]
    fn test_get_ports_command() {
        let app = mock_builder()
            .invoke_handler(tauri::generate_handler![get_ports])
            .build()
            .unwrap();

        // 테스트 로직
    }
}
```

---

## E2E 테스트 (선택)

### WebdriverIO 설정

Tauri는 WebDriver 프로토콜을 지원합니다 (Linux/Windows).

**설치:**
```bash
npm install -D @wdio/cli webdriverio
npx wdio config
```

**wdio.conf.ts:**
```typescript
export const config = {
  runner: 'local',
  specs: ['./tests/e2e/**/*.spec.ts'],
  capabilities: [{
    browserName: 'chrome',
    'tauri:options': {
      application: './src-tauri/target/release/devtoolkit',
    },
  }],
  framework: 'mocha',
};
```

**E2E 테스트 예시:**
```typescript
// tests/e2e/port-manager.spec.ts
describe('Port Manager', () => {
  it('should display port list', async () => {
    await browser.url('/ports');

    const table = await $('table');
    await expect(table).toBeDisplayed();

    const rows = await $$('tbody tr');
    expect(rows.length).toBeGreaterThan(0);
  });

  it('should refresh ports on button click', async () => {
    const refreshBtn = await $('button[aria-label="Refresh"]');
    await refreshBtn.click();

    // 로딩 상태 확인
    const loading = await $('[data-loading="true"]');
    await expect(loading).toBeDisplayed();
  });
});
```

---

## 테스트 커버리지 목표

| 영역 | 목표 | 우선순위 |
|------|------|---------|
| Rust Services | 80%+ | 높음 |
| Rust Parsers | 90%+ | 높음 |
| React Hooks | 70%+ | 중간 |
| React Components | 60%+ | 중간 |
| E2E | 주요 흐름 | 낮음 |

---

## CI/CD 통합

### GitHub Actions

**.github/workflows/test.yml:**
```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-rust:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Run Rust tests
        run: cargo test --manifest-path src-tauri/Cargo.toml

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## 테스트 Best Practices

### 1. 테스트 명명 규칙

```typescript
// Good
it('should display error message when API fails', () => {});
it('returns empty array when no ports found', () => {});

// Bad
it('test 1', () => {});
it('works', () => {});
```

### 2. AAA 패턴

```typescript
it('kills process when kill button clicked', async () => {
  // Arrange
  const mockKill = vi.fn().mockResolvedValue(true);
  vi.mocked(invoke).mockImplementation(mockKill);

  render(<PortRow port={mockPort} />);

  // Act
  const killButton = screen.getByRole('button', { name: /kill/i });
  await userEvent.click(killButton);

  // Assert
  expect(mockKill).toHaveBeenCalledWith('kill_process', { pid: 1234 });
});
```

### 3. 테스트 격리

```typescript
beforeEach(() => {
  vi.clearAllMocks();
  // 상태 초기화
});

afterEach(() => {
  // 정리
});
```

### 4. 의미 있는 Assertion

```typescript
// Good
expect(screen.getByRole('button')).toBeDisabled();
expect(result.current.ports).toHaveLength(3);

// Bad
expect(result).toBeTruthy();
```

---

## 참고 자료

- [Vitest Documentation](https://vitest.dev/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Tauri Testing](https://v2.tauri.app/develop/tests/)
- [cargo test](https://doc.rust-lang.org/cargo/commands/cargo-test.html)
- [mockall](https://docs.rs/mockall/latest/mockall/)
