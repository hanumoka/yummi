# Yuumi Terminal 기술 아키텍처

> Tauri 2.0 기반 크로스 플랫폼 터미널 앱 아키텍처

## 개요

### 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Yuumi Terminal Application                        │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                      Frontend (WebView)                             │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐   │  │
│  │  │   React     │  │  xterm.js   │  │    Tailwind CSS         │   │  │
│  │  │ Components  │  │  + WebGL    │  │    + DaisyUI            │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────────────┘   │  │
│  │                           │                                        │  │
│  │                    invoke() / listen()                            │  │
│  └───────────────────────────┼───────────────────────────────────────┘  │
│                              │ IPC (JSON-RPC)                           │
│  ┌───────────────────────────┼───────────────────────────────────────┐  │
│  │                      Backend (Rust)                                │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐   │  │
│  │  │   Tauri     │  │    PTY      │  │       SSH/SFTP          │   │  │
│  │  │    Core     │  │   Service   │  │       (russh)           │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────────────┘   │  │
│  │                           │                                        │  │
│  └───────────────────────────┼───────────────────────────────────────┘  │
├──────────────────────────────┼──────────────────────────────────────────┤
│                              │                                          │
│  ┌───────────────────────────┼───────────────────────────────────────┐  │
│  │                    Operating System                                │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐   │  │
│  │  │  PTY/ConPTY │  │    Shell    │  │      Network            │   │  │
│  │  │   Layer     │  │   Process   │  │      (SSH/TCP)          │   │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 핵심 컴포넌트

### 1. 터미널 렌더링 (xterm.js)

```
┌─────────────────────────────────────────────────────────────────┐
│                     xterm.js Architecture                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────┐    ┌─────────────────┐                    │
│   │   Terminal      │    │   WebGL         │                    │
│   │   Instance      │───▶│   Renderer      │──▶ GPU Accelerated │
│   └─────────────────┘    └─────────────────┘                    │
│            │                                                     │
│            │  Addons                                             │
│            ▼                                                     │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────────┐  │   │
│   │  │   Fit   │  │ Search  │  │ WebLinks│  │ Unicode11 │  │   │
│   │  │  Addon  │  │  Addon  │  │  Addon  │  │   Addon   │  │   │
│   │  └─────────┘  └─────────┘  └─────────┘  └───────────┘  │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**사용 Addons:**
| Addon | 용도 |
|-------|------|
| `@xterm/addon-webgl` | GPU 가속 렌더링 |
| `@xterm/addon-fit` | 컨테이너 크기에 맞춤 |
| `@xterm/addon-search` | 터미널 내 검색 |
| `@xterm/addon-web-links` | URL 클릭 가능 |
| `@xterm/addon-unicode11` | 유니코드 지원 |
| `@xterm/addon-serialize` | 스크롤백 직렬화 |

---

### 2. PTY 레이어

```
┌─────────────────────────────────────────────────────────────────┐
│                        PTY Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Frontend                    Backend (Rust)                     │
│                                                                  │
│   ┌─────────────┐            ┌─────────────────────────────┐    │
│   │  xterm.js   │            │      PTY Manager            │    │
│   │  Terminal   │            │  ┌─────────────────────┐    │    │
│   │             │◀──events───│  │   Session Registry   │    │    │
│   │             │            │  │   HashMap<id, Pty>   │    │    │
│   └──────┬──────┘            │  └─────────────────────┘    │    │
│          │                    │             │                │    │
│          │ write()           │             ▼                │    │
│          ▼                    │  ┌─────────────────────┐    │    │
│   ┌─────────────┐            │  │   portable-pty       │    │    │
│   │   Tauri     │───invoke──▶│  │   ┌─────────────┐   │    │    │
│   │   invoke    │            │  │   │ PtyPair     │   │    │    │
│   └─────────────┘            │  │   │  - master   │   │    │    │
│                               │  │   │  - slave    │   │    │    │
│                               │  │   └─────────────┘   │    │    │
│                               │  └─────────────────────┘    │    │
│                               └─────────────────────────────┘    │
│                                                                  │
│   Platform-specific PTY:                                         │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│   │  Windows    │  │   Linux     │  │      macOS          │    │
│   │  ConPTY     │  │   PTY       │  │      PTY            │    │
│   └─────────────┘  └─────────────┘  └─────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**PTY 데이터 흐름:**
```
User Input → xterm.js → invoke('write_to_pty') → PTY Master → Shell Process
                                                        ↓
User Display ← xterm.js ← listen('pty-data') ← PTY Master ← Shell Output
```

---

### 3. SSH/SFTP 레이어

```
┌─────────────────────────────────────────────────────────────────┐
│                     SSH/SFTP Architecture                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                    SSH Session Manager                     │  │
│   │  ┌────────────────────────────────────────────────────┐  │  │
│   │  │              Connection Pool                        │  │  │
│   │  │   HashMap<session_id, SshSession>                  │  │  │
│   │  └────────────────────────────────────────────────────┘  │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│           ┌──────────────┼──────────────┐                       │
│           ▼              ▼              ▼                       │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐      │
│   │  Terminal   │ │   SFTP      │ │   Port Forward      │      │
│   │  Channel    │ │   Channel   │ │   Channels          │      │
│   └─────────────┘ └─────────────┘ └─────────────────────┘      │
│           │              │              │                       │
│           └──────────────┼──────────────┘                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                       russh                               │  │
│   │   (async SSH client with modern cryptography)            │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                    TCP Connection                         │  │
│   │              (with optional Jump Host)                    │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**인증 방식:**
| 방식 | 구현 |
|------|------|
| Password | 직접 입력 (메모리에만 보관) |
| Key | 개인키 파일 로드 |
| Agent | SSH Agent 연동 (ssh-agent, Pageant) |

**Jump Host 연결:**
```
Client → Jump Host (SSH) → Target Host (SSH)
         ↓
    ProxyCommand 스타일 터널링
```

---

### 4. Command Blocks (Shell Integration)

```
┌─────────────────────────────────────────────────────────────────┐
│                   Command Blocks Architecture                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Shell Output Stream                                            │
│   ───────────────────────────────────────────────────────────   │
│                                                                  │
│   \033]133;A\007  ← 프롬프트 시작                                │
│   $ ls -la                                                       │
│   \033]133;B\007  ← 명령어 실행 시작                             │
│   drwxr-xr-x  5 user  staff   160 Jan 21 10:00 .                │
│   drwxr-xr-x  8 user  staff   256 Jan 21 09:00 ..               │
│   \033]133;C\007  ← 명령어 완료                                  │
│   \033]133;D;0\007  ← 종료 코드 (0 = 성공)                       │
│                                                                  │
│   ───────────────────────────────────────────────────────────   │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                   OSC 133 Parser                          │  │
│   │   - 시퀀스 감지 및 파싱                                    │  │
│   │   - 블록 경계 결정                                         │  │
│   │   - 종료 코드 추출                                         │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                  Block Manager                            │  │
│   │   ┌────────────────────────────────────────────────────┐ │  │
│   │   │ Block { id, command, output, exitCode, collapsed } │ │  │
│   │   │ Block { id, command, output, exitCode, collapsed } │ │  │
│   │   │ Block { id, command, output, exitCode, collapsed } │ │  │
│   │   └────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                  Block UI Component                       │  │
│   │   ┌────────────────────────────────────────────────────┐ │  │
│   │   │ ▶ $ ls -la                            [✓] [📋] [▼] │ │  │
│   │   │   drwxr-xr-x  5 user  staff   160 ...              │ │  │
│   │   │   drwxr-xr-x  8 user  staff   256 ...              │ │  │
│   │   └────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Shell Integration 스크립트:**
| Shell | 설치 위치 |
|-------|-----------|
| Bash | `~/.bashrc` |
| Zsh | `~/.zshrc` |
| PowerShell | `$PROFILE` |
| Fish | `~/.config/fish/config.fish` |

---

### 5. 탭 & 분할 창 관리

```
┌─────────────────────────────────────────────────────────────────┐
│                      Tab & Pane Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                     Tab Manager                           │  │
│   │   ┌────────────────────────────────────────────────────┐ │  │
│   │   │  Tabs: [ Tab1, Tab2, Tab3, ... ]                   │ │  │
│   │   │  ActiveTabId: "tab-2"                              │ │  │
│   │   └────────────────────────────────────────────────────┘ │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                       Tab                                 │  │
│   │   { id, title, type: 'local' | 'ssh', rootPane }         │  │
│   └──────────────────────────────────────────────────────────┘  │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │                   Pane Tree                               │  │
│   │                                                           │  │
│   │                    ┌───────┐                              │  │
│   │                    │ Split │                              │  │
│   │                    │ (H)   │                              │  │
│   │                    └───┬───┘                              │  │
│   │              ┌─────────┴─────────┐                        │  │
│   │              ▼                   ▼                        │  │
│   │        ┌───────┐           ┌───────┐                      │  │
│   │        │ Pane1 │           │ Split │                      │  │
│   │        │ (PTY) │           │ (V)   │                      │  │
│   │        └───────┘           └───┬───┘                      │  │
│   │                          ┌─────┴─────┐                    │  │
│   │                          ▼           ▼                    │  │
│   │                    ┌───────┐   ┌───────┐                  │  │
│   │                    │ Pane2 │   │ Pane3 │                  │  │
│   │                    │ (SSH) │   │ (PTY) │                  │  │
│   │                    └───────┘   └───────┘                  │  │
│   │                                                           │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   Visual Layout:                                                 │
│   ┌─────────────────┬────────────────────────────────────────┐  │
│   │                 │              Pane 2                     │  │
│   │     Pane 1      ├────────────────────────────────────────┤  │
│   │                 │              Pane 3                     │  │
│   └─────────────────┴────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Pane 타입:**
```typescript
type PaneNode =
  | { type: 'terminal'; sessionId: string }
  | { type: 'split'; direction: 'horizontal' | 'vertical'; children: [PaneNode, PaneNode]; ratio: number };
```

---

## 데이터 흐름

### 로컬 터미널 데이터 흐름

```
┌─────────────────────────────────────────────────────────────────┐
│                  Local Terminal Data Flow                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. User Input (Keypress)                                        │
│         │                                                        │
│         ▼                                                        │
│  2. xterm.js onData callback                                     │
│         │                                                        │
│         ▼                                                        │
│  3. invoke('write_to_pty', { sessionId, data })                  │
│         │                                                        │
│         ▼                                                        │
│  4. Rust: pty.write(data)                                        │
│         │                                                        │
│         ▼                                                        │
│  5. Shell Process receives input                                 │
│         │                                                        │
│         ▼                                                        │
│  6. Shell Process generates output                               │
│         │                                                        │
│         ▼                                                        │
│  7. Rust: async read loop                                        │
│         │                                                        │
│         ▼                                                        │
│  8. emit('pty-data', { sessionId, data })                        │
│         │                                                        │
│         ▼                                                        │
│  9. Frontend: listen('pty-data')                                 │
│         │                                                        │
│         ▼                                                        │
│ 10. xterm.js terminal.write(data)                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### SSH 터미널 데이터 흐름

```
┌─────────────────────────────────────────────────────────────────┐
│                   SSH Terminal Data Flow                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. User Input (Keypress)                                        │
│         │                                                        │
│         ▼                                                        │
│  2. xterm.js onData callback                                     │
│         │                                                        │
│         ▼                                                        │
│  3. invoke('ssh_write', { sessionId, data })                     │
│         │                                                        │
│         ▼                                                        │
│  4. Rust: ssh_channel.write(data)                                │
│         │                                                        │
│         ▼                                                        │
│  5. [Network] → Remote SSH Server                                │
│         │                                                        │
│         ▼                                                        │
│  6. Remote Shell Process                                         │
│         │                                                        │
│         ▼                                                        │
│  7. [Network] ← Remote SSH Server                                │
│         │                                                        │
│         ▼                                                        │
│  8. Rust: async channel read loop                                │
│         │                                                        │
│         ▼                                                        │
│  9. emit('ssh-data', { sessionId, data })                        │
│         │                                                        │
│         ▼                                                        │
│ 10. xterm.js terminal.write(data)                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 상태 관리

### Frontend State (Zustand)

```typescript
// stores/terminalStore.ts
interface TerminalStore {
  // Tabs
  tabs: Tab[];
  activeTabId: string | null;

  // Actions
  addTab: (type: 'local' | 'ssh', config?: TabConfig) => void;
  closeTab: (id: string) => void;
  setActiveTab: (id: string) => void;

  // Panes
  splitPane: (tabId: string, paneId: string, direction: 'h' | 'v') => void;
  closePane: (tabId: string, paneId: string) => void;
  resizePane: (tabId: string, paneId: string, ratio: number) => void;
}

// stores/sshStore.ts
interface SshStore {
  connections: SavedConnection[];
  activeSessions: Map<string, SshSession>;

  connect: (config: SshConnectionConfig) => Promise<string>;
  disconnect: (sessionId: string) => void;
}

// stores/settingsStore.ts
interface SettingsStore {
  settings: Settings;

  loadSettings: () => Promise<void>;
  saveSettings: (settings: Partial<Settings>) => Promise<void>;
}
```

### Backend State (Rust)

```rust
// state.rs
pub struct AppState {
    // PTY 세션 관리
    pub pty_sessions: Mutex<HashMap<String, PtySession>>,

    // SSH 세션 관리
    pub ssh_sessions: Mutex<HashMap<String, SshSession>>,

    // 설정
    pub config: Mutex<AppConfig>,
}

pub struct PtySession {
    pub id: String,
    pub pty: PtyPair,
    pub shell: String,
    pub created_at: DateTime<Utc>,
}

pub struct SshSession {
    pub id: String,
    pub client: russh::client::Handle,
    pub channels: HashMap<String, Channel>,
    pub host: String,
    pub username: String,
}
```

---

## 보안 모델

### Tauri Capabilities

```json
{
  "$schema": "https://v2.tauri.app/schema/capabilities.json",
  "identifier": "default",
  "description": "Default capabilities for Yuumi Terminal",
  "windows": ["main", "quick-terminal"],
  "permissions": [
    "core:default",
    "shell:allow-spawn",
    "fs:allow-read",
    "fs:allow-write",
    {
      "identifier": "fs:scope",
      "allow": [
        "$HOME/**",
        "$APPDATA/**"
      ]
    },
    "global-shortcut:allow-register",
    "global-shortcut:allow-unregister"
  ]
}
```

### SSH 키 보안

| 항목 | 처리 방식 |
|------|-----------|
| 비밀번호 | 메모리에만 보관, 저장 안함 |
| 개인키 | 파일 시스템에서 읽기, 복사 안함 |
| Passphrase | 입력 시 메모리에만, 저장 옵션 |
| Known Hosts | `~/.ssh/known_hosts` 또는 앱 디렉토리 |

---

## 플랫폼별 차이점

### PTY 구현

| 플랫폼 | PTY API | 기본 셸 |
|--------|---------|---------|
| Windows | ConPTY | PowerShell, CMD |
| Linux | PTY | bash, zsh |
| macOS | PTY | zsh, bash |

### 시스템 경로

| 항목 | Windows | Linux | macOS |
|------|---------|-------|-------|
| 설정 저장 | `%APPDATA%\yuumi` | `~/.config/yuumi` | `~/Library/Application Support/yuumi` |
| SSH 키 | `%USERPROFILE%\.ssh` | `~/.ssh` | `~/.ssh` |
| 로그 | `%APPDATA%\yuumi\logs` | `~/.local/share/yuumi/logs` | `~/Library/Logs/yuumi` |

### Quick Terminal (글로벌 단축키)

| 플랫폼 | API |
|--------|-----|
| Windows | RegisterHotKey / tauri-plugin-global-shortcut |
| Linux | X11 grab / Wayland protocols |
| macOS | CGEventTap / AXObserver |

---

## 프로젝트 구조

```
yuumi/
├── src/                              # Frontend
│   ├── main.tsx                      # React 진입점
│   ├── App.tsx                       # 메인 앱 컴포넌트
│   ├── components/
│   │   ├── layout/
│   │   │   ├── AppShell.tsx          # 전체 레이아웃
│   │   │   ├── Sidebar.tsx           # 사이드바
│   │   │   ├── TabBar.tsx            # 탭 바
│   │   │   └── StatusBar.tsx         # 상태 바
│   │   ├── terminal/
│   │   │   ├── Terminal.tsx          # xterm.js 래퍼
│   │   │   ├── TerminalPane.tsx      # 단일 터미널 패널
│   │   │   ├── SplitContainer.tsx    # 분할 컨테이너
│   │   │   └── CommandBlock.tsx      # 명령 블록 UI
│   │   ├── ssh/
│   │   │   ├── ConnectionManager.tsx # 연결 관리자
│   │   │   ├── ConnectionForm.tsx    # 연결 폼
│   │   │   └── SftpBrowser.tsx       # SFTP 브라우저
│   │   ├── snippets/
│   │   │   ├── SnippetPanel.tsx      # 스니펫 패널
│   │   │   ├── SnippetEditor.tsx     # 스니펫 편집기
│   │   │   └── SnippetPalette.tsx    # 빠른 실행 팔레트
│   │   └── settings/
│   │       ├── SettingsDialog.tsx    # 설정 다이얼로그
│   │       └── ThemeEditor.tsx       # 테마 편집기
│   ├── hooks/
│   │   ├── useTerminal.ts            # 터미널 훅
│   │   ├── usePty.ts                 # PTY 통신 훅
│   │   ├── useSsh.ts                 # SSH 연결 훅
│   │   └── useShortcuts.ts           # 단축키 훅
│   ├── stores/
│   │   ├── terminalStore.ts          # 터미널 상태
│   │   ├── sshStore.ts               # SSH 상태
│   │   ├── snippetStore.ts           # 스니펫 상태
│   │   └── settingsStore.ts          # 설정 상태
│   ├── types/
│   │   └── index.ts                  # 공유 타입
│   └── utils/
│       ├── api.ts                    # Tauri invoke 래퍼
│       └── shellIntegration.ts       # Shell Integration 유틸
│
├── src-tauri/                        # Backend
│   ├── src/
│   │   ├── main.rs                   # Tauri 진입점
│   │   ├── lib.rs                    # 라이브러리 루트
│   │   ├── commands/
│   │   │   ├── mod.rs                # 모듈 export
│   │   │   ├── pty.rs                # PTY 명령
│   │   │   ├── ssh.rs                # SSH 명령
│   │   │   ├── sftp.rs               # SFTP 명령
│   │   │   ├── snippets.rs           # 스니펫 명령
│   │   │   └── settings.rs           # 설정 명령
│   │   ├── services/
│   │   │   ├── mod.rs
│   │   │   ├── pty_service.rs        # PTY 관리
│   │   │   ├── ssh_service.rs        # SSH 클라이언트
│   │   │   └── sftp_service.rs       # SFTP 클라이언트
│   │   ├── models/
│   │   │   ├── mod.rs
│   │   │   ├── connection.rs         # SSH 연결 모델
│   │   │   ├── snippet.rs            # 스니펫 모델
│   │   │   └── settings.rs           # 설정 모델
│   │   ├── utils/
│   │   │   ├── mod.rs
│   │   │   ├── platform.rs           # 플랫폼 유틸
│   │   │   └── error.rs              # 에러 타입
│   │   └── state.rs                  # 앱 상태
│   ├── capabilities/
│   │   └── default.json              # 권한 설정
│   ├── Cargo.toml                    # Rust 의존성
│   └── tauri.conf.json               # Tauri 설정
│
├── package.json
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── docs/                             # 문서
```

---

## 핵심 의존성

### Frontend (npm)

| 패키지 | 용도 |
|--------|------|
| `react` | UI 프레임워크 |
| `@xterm/xterm` | 터미널 에뮬레이터 |
| `@xterm/addon-webgl` | GPU 렌더링 |
| `@xterm/addon-fit` | 크기 맞춤 |
| `zustand` | 상태 관리 |
| `tailwindcss` | CSS 프레임워크 |
| `daisyui` | UI 컴포넌트 |
| `@tauri-apps/api` | Tauri API |

### Backend (Cargo)

| 크레이트 | 용도 |
|----------|------|
| `tauri` | 앱 프레임워크 |
| `portable-pty` | PTY 생성/관리 |
| `russh` | SSH 클라이언트 |
| `serde` | 직렬화 |
| `tokio` | 비동기 런타임 |
| `uuid` | 세션 ID 생성 |

---

## 참고 자료

- [Tauri Architecture](https://v2.tauri.app/concept/architecture/)
- [xterm.js Documentation](https://xtermjs.org/docs/)
- [russh Documentation](https://docs.rs/russh/)
- [portable-pty](https://docs.rs/portable-pty/)
