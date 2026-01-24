# 터미널 코어 기능 스펙

## 개요

Yuumi Terminal의 핵심 터미널 기능 정의

---

## 1. 멀티 탭

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| TAB-01 | 탭 생성 | 새 탭 생성 (단축키, 버튼) | P0 |
| TAB-02 | 탭 닫기 | 탭 닫기 (X 버튼, 단축키) | P0 |
| TAB-03 | 탭 전환 | 클릭, 단축키로 탭 전환 | P0 |
| TAB-04 | 탭 순서 변경 | 드래그앤드롭으로 순서 변경 | P1 |
| TAB-05 | 탭 복제 | 현재 탭 복제 | P2 |
| TAB-06 | 탭 이름 변경 | 더블클릭으로 이름 편집 | P1 |
| TAB-07 | 탭 컬러 | 탭별 색상 지정 | P2 |
| TAB-08 | 탭 고정 | 탭 고정 (닫기 방지) | P2 |

### 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 새 탭 | Ctrl+T | Cmd+T |
| 탭 닫기 | Ctrl+W | Cmd+W |
| 다음 탭 | Ctrl+Tab | Cmd+Shift+] |
| 이전 탭 | Ctrl+Shift+Tab | Cmd+Shift+[ |
| 탭 1~9 | Ctrl+1~9 | Cmd+1~9 |

### UI 디자인

```
┌──────────────────────────────────────────────────────┐
│ [🖥️ Local] [📡 server-1] [📡 server-2] [+]     [≡] │
└──────────────────────────────────────────────────────┘
     ↑ 활성 탭        ↑ 비활성 탭      ↑ 새 탭  ↑ 메뉴
```

### 데이터 모델

```typescript
interface Tab {
  id: string;
  title: string;
  type: 'local' | 'ssh';
  connectionId?: string;  // SSH 연결 시
  ptyId: string;
  color?: string;
  isPinned: boolean;
  createdAt: Date;
}
```

---

## 2. 분할 창 (Split Panes)

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SPLIT-01 | 수평 분할 | 창을 좌우로 분할 | P0 |
| SPLIT-02 | 수직 분할 | 창을 상하로 분할 | P0 |
| SPLIT-03 | 리사이즈 | 드래그로 크기 조절 | P0 |
| SPLIT-04 | 포커스 이동 | 단축키로 창 간 이동 | P0 |
| SPLIT-05 | 창 닫기 | 분할된 창 닫기 | P0 |
| SPLIT-06 | 창 최대화 | 단일 창 최대화/복원 | P1 |
| SPLIT-07 | 레이아웃 저장 | 분할 레이아웃 저장 | P2 |

### 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 수평 분할 | Ctrl+Shift+H | Cmd+Shift+H |
| 수직 분할 | Ctrl+Shift+V | Cmd+Shift+V |
| 포커스 좌 | Alt+Left | Opt+Left |
| 포커스 우 | Alt+Right | Opt+Right |
| 포커스 상 | Alt+Up | Opt+Up |
| 포커스 하 | Alt+Down | Opt+Down |
| 창 닫기 | Ctrl+Shift+W | Cmd+Shift+W |

### UI 디자인

```
┌─────────────────────┬─────────────────────┐
│                     │                     │
│    Pane 1          │    Pane 2          │
│    (focused)        │                     │
│                     │                     │
├─────────────────────┴─────────────────────┤
│                                           │
│              Pane 3                       │
│                                           │
└───────────────────────────────────────────┘
```

### 데이터 모델

```typescript
interface PaneLayout {
  type: 'leaf' | 'horizontal' | 'vertical';
  children?: PaneLayout[];
  paneId?: string;
  ratio?: number;  // 분할 비율 (0~1)
}

interface Pane {
  id: string;
  tabId: string;
  ptyId: string;
  isFocused: boolean;
}
```

---

## 3. 멀티 셸 지원

### 지원 셸 목록

| 플랫폼 | 셸 | 경로 |
|--------|-----|------|
| Windows | PowerShell | `pwsh.exe` / `powershell.exe` |
| Windows | CMD | `cmd.exe` |
| Windows | Git Bash | `C:\Program Files\Git\bin\bash.exe` |
| Windows | WSL | `wsl.exe` |
| Linux | Bash | `/bin/bash` |
| Linux | Zsh | `/bin/zsh` |
| Linux | Fish | `/usr/bin/fish` |
| macOS | Zsh | `/bin/zsh` |
| macOS | Bash | `/bin/bash` |

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SHELL-01 | 셸 감지 | 시스템 설치된 셸 자동 감지 | P0 |
| SHELL-02 | 기본 셸 설정 | 기본 셸 선택 | P0 |
| SHELL-03 | 프로필별 셸 | 프로필마다 다른 셸 지정 | P1 |
| SHELL-04 | 시작 명령어 | 셸 시작 시 실행할 명령어 | P1 |
| SHELL-05 | 환경변수 | 셸별 환경변수 설정 | P2 |

### 데이터 모델

```typescript
interface ShellProfile {
  id: string;
  name: string;
  shell: string;       // 셸 경로
  args?: string[];     // 시작 인자
  cwd?: string;        // 시작 디렉토리
  env?: Record<string, string>;  // 환경변수
  icon?: string;
}
```

---

## 4. 렌더링 (xterm.js)

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| RENDER-01 | WebGL 렌더러 | GPU 가속 렌더링 | P0 |
| RENDER-02 | 폴백 렌더러 | WebGL 미지원 시 Canvas | P0 |
| RENDER-03 | True Color | 24-bit 색상 지원 | P0 |
| RENDER-04 | 유니코드 | 완전한 유니코드 지원 | P0 |
| RENDER-05 | 리가처 | 폰트 리가처 지원 | P1 |
| RENDER-06 | 이미지 | 인라인 이미지 (Sixel/iTerm2) | P2 |

### xterm.js 설정

```typescript
const terminalOptions: ITerminalOptions = {
  cursorBlink: true,
  cursorStyle: 'block',
  fontSize: 14,
  fontFamily: 'JetBrains Mono, Consolas, monospace',
  theme: {
    background: '#1e1e1e',
    foreground: '#d4d4d4',
    cursor: '#ffffff',
    // ... 색상 스킴
  },
  allowTransparency: true,
  scrollback: 10000,
  rendererType: 'webgl',  // 또는 'canvas'
};
```

### Addon 사용

```typescript
import { WebglAddon } from 'xterm-addon-webgl';
import { FitAddon } from 'xterm-addon-fit';
import { SearchAddon } from 'xterm-addon-search';
import { WebLinksAddon } from 'xterm-addon-web-links';

// 적용
terminal.loadAddon(new WebglAddon());
terminal.loadAddon(fitAddon);
terminal.loadAddon(new SearchAddon());
terminal.loadAddon(new WebLinksAddon());
```

---

## 5. 검색

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SEARCH-01 | 텍스트 검색 | 버퍼 내 텍스트 검색 | P0 |
| SEARCH-02 | 하이라이트 | 검색 결과 하이라이트 | P0 |
| SEARCH-03 | 이전/다음 | 검색 결과 탐색 | P0 |
| SEARCH-04 | 정규식 | 정규식 검색 지원 | P1 |
| SEARCH-05 | 대소문자 | 대소문자 구분 옵션 | P1 |

### 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 검색 열기 | Ctrl+F | Cmd+F |
| 다음 결과 | F3 / Enter | Cmd+G |
| 이전 결과 | Shift+F3 | Cmd+Shift+G |
| 검색 닫기 | Esc | Esc |

### UI 디자인

```
┌─────────────────────────────────────────────┐
│ 🔍 [검색어 입력____________] [<] [>] [×]    │
│    ☐ 대소문자 구분  ☐ 정규식  (3/15)        │
└─────────────────────────────────────────────┘
```

---

## 6. 히스토리 / 스크롤백

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| HIST-01 | 스크롤백 버퍼 | 설정 가능한 스크롤백 크기 | P0 |
| HIST-02 | 무제한 옵션 | 무제한 히스토리 옵션 | P2 |
| HIST-03 | 히스토리 클리어 | 버퍼 지우기 | P1 |
| HIST-04 | 히스토리 저장 | 세션 히스토리 파일 저장 | P2 |

### 설정

```typescript
interface HistorySettings {
  scrollbackLines: number;    // 기본 10000
  unlimited: boolean;         // 무제한 모드
  saveToFile: boolean;        // 파일 저장 여부
  savePath?: string;          // 저장 경로
}
```

---

## 7. 복사/붙여넣기

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| CLIP-01 | 텍스트 복사 | 선택 영역 복사 | P0 |
| CLIP-02 | 텍스트 붙여넣기 | 클립보드 붙여넣기 | P0 |
| CLIP-03 | 선택 시 자동 복사 | 선택만으로 복사 (옵션) | P1 |
| CLIP-04 | 우클릭 붙여넣기 | 우클릭으로 붙여넣기 (옵션) | P1 |
| CLIP-05 | 직사각형 선택 | Alt+드래그로 블록 선택 | P2 |

### 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 복사 | Ctrl+Shift+C | Cmd+C |
| 붙여넣기 | Ctrl+Shift+V | Cmd+V |

---

## 8. 테마 / 외관

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| THEME-01 | 라이트/다크 | 라이트/다크 모드 | P0 |
| THEME-02 | 컬러 스킴 | 내장 컬러 스킴 | P0 |
| THEME-03 | 커스텀 테마 | 사용자 정의 테마 | P1 |
| THEME-04 | 폰트 설정 | 폰트, 크기 설정 | P0 |
| THEME-05 | 투명도 | 배경 투명도 | P2 |
| THEME-06 | 배경 이미지 | 배경 이미지 설정 | P2 |

### 내장 컬러 스킴

- Dracula
- One Dark
- Solarized Dark/Light
- Monokai
- Nord
- Gruvbox
- Tokyo Night

### 데이터 모델

```typescript
interface Theme {
  id: string;
  name: string;
  type: 'light' | 'dark';
  colors: {
    background: string;
    foreground: string;
    cursor: string;
    cursorAccent: string;
    selection: string;
    black: string;
    red: string;
    green: string;
    yellow: string;
    blue: string;
    magenta: string;
    cyan: string;
    white: string;
    brightBlack: string;
    brightRed: string;
    brightGreen: string;
    brightYellow: string;
    brightBlue: string;
    brightMagenta: string;
    brightCyan: string;
    brightWhite: string;
  };
}
```

---

## Tauri Commands

### PTY 관련

```rust
#[tauri::command]
async fn create_pty(shell: String, cwd: Option<String>, env: Option<HashMap<String, String>>) -> Result<String, String>;

#[tauri::command]
async fn write_pty(pty_id: String, data: Vec<u8>) -> Result<(), String>;

#[tauri::command]
async fn resize_pty(pty_id: String, cols: u16, rows: u16) -> Result<(), String>;

#[tauri::command]
async fn close_pty(pty_id: String) -> Result<(), String>;

// PTY 출력은 이벤트로 전송
// Event: "pty-output" { pty_id: String, data: Vec<u8> }
```

### 셸 관련

```rust
#[tauri::command]
fn get_available_shells() -> Vec<ShellInfo>;

#[tauri::command]
fn get_default_shell() -> String;
```

### 테마 관련

```rust
#[tauri::command]
fn get_themes() -> Vec<Theme>;

#[tauri::command]
fn save_custom_theme(theme: Theme) -> Result<(), String>;
```
