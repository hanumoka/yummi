# Terminal Manager 기능 명세서

> 내장 터미널 에뮬레이터 및 Claude Code 통합

## 개요

Terminal Manager는 DevToolkit 내에 xterm.js 기반 터미널 에뮬레이터를 제공하여, Windows 터미널에서 Claude Code CLI 사용 시 발생하는 렌더링 문제를 해결합니다.

**해결하는 문제:**
- [터미널 렌더링 이슈](https://github.com/anthropics/claude-code/issues/14617) - 좁은 창에서 디스플레이 손상
- [텍스트 잘림/정렬 오류](https://github.com/anthropics/claude-code/issues/14587) - 응답이 중앙에 표시되고 콘텐츠 누락
- [/terminal-setup 오류](https://github.com/anthropics/claude-code/issues/8208) - Shift+Enter 설정 불가
- [Interactive 모드 프리징](https://github.com/anthropics/claude-code/issues/7171) - 입력 후 완전히 멈춤

**핵심 기술:**
- **xterm.js**: 자체 렌더링으로 Windows Terminal 문제 우회
- **tauri-plugin-pty**: Rust 기반 PTY(의사 터미널) 관리
- **WebGL 렌더러**: Windows에서 고성능 렌더링

---

## 요구사항

### 기능 요구사항

| ID | 기능 | 설명 | MVP |
|----|------|------|-----|
| **내장 터미널** ||||
| TM-01 | 터미널 에뮬레이터 | xterm.js 기반 터미널 렌더링 | ✅ |
| TM-02 | PTY 연결 | tauri-plugin-pty를 통한 쉘 연결 | ✅ |
| TM-03 | 다중 탭 | 여러 터미널 세션 동시 관리 | ✅ |
| TM-04 | 쉘 선택 | PowerShell, CMD, Git Bash, WSL 선택 | ✅ |
| TM-05 | 탭 이름 변경 | 탭 이름 커스터마이징 | ⬜ |
| TM-06 | 세션 저장/복원 | 터미널 세션 상태 유지 | ⬜ |
| **Claude Code 연동** ||||
| TM-07 | Claude CLI 실행 | 내장 터미널에서 claude 명령 실행 | ✅ |
| TM-08 | 환경변수 관리 | ANTHROPIC_API_KEY 등 환경변수 설정 | ⬜ |
| TM-09 | 빠른 실행 버튼 | claude, claude -c 원클릭 실행 | ⬜ |
| **설정 및 커스터마이징** ||||
| TM-10 | 폰트 설정 | 폰트 패밀리, 크기 지정 | ⬜ |
| TM-11 | 색상 테마 | 터미널 색상 커스터마이징 | ⬜ |
| TM-12 | 스크롤백 설정 | 스크롤 히스토리 라인 수 | ⬜ |
| **성능 최적화** ||||
| TM-13 | WebGL 렌더러 | WebGL 렌더러 사용 (Windows 권장) | ✅ |
| TM-14 | Canvas 폴백 | WebGL 미지원 시 Canvas 렌더러 | ✅ |

### 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| Windows 버전 | Windows 10 1809+ (ConPTY 필요) |
| 한글 입력 | IME 지원 필수 |
| 성능 | 60fps 렌더링, 지연 최소화 |
| 스크롤백 | 기본 10,000줄 |

---

## 데이터 모델

### TypeScript 인터페이스

```typescript
// src/types/terminal.ts

// 터미널 세션 정보
export interface TerminalSession {
  id: string;                    // UUID
  name: string;                  // 탭 이름 (기본: Shell 이름)
  shellType: ShellType;          // 사용 중인 쉘
  pid: number | null;            // 프로세스 ID
  cwd: string;                   // 현재 작업 디렉토리
  state: SessionState;           // 세션 상태
  createdAt: string;             // ISO 8601
  lastActivity: string;          // 마지막 활동 시간
}

export type ShellType =
  | 'powershell'      // Windows PowerShell
  | 'pwsh'            // PowerShell Core
  | 'cmd'             // Command Prompt
  | 'git-bash'        // Git Bash
  | 'wsl'             // WSL (기본 배포판)
  | 'bash'            // Linux/macOS bash
  | 'zsh';            // macOS zsh

export type SessionState =
  | 'connecting'      // 연결 중
  | 'connected'       // 연결됨
  | 'disconnected'    // 연결 끊김
  | 'error';          // 에러

// 사용 가능한 쉘 정보
export interface AvailableShell {
  type: ShellType;
  label: string;                 // UI 표시 이름
  path: string;                  // 실행 경로
  args: string[];                // 시작 인수
  available: boolean;            // 시스템에서 사용 가능 여부
  icon: string;                  // 아이콘 식별자
}

// 터미널 설정
export interface TerminalSettings {
  defaultShell: ShellType;
  fontSize: number;              // 기본: 14
  fontFamily: string;            // 기본: 'Consolas, "Cascadia Code", monospace'
  lineHeight: number;            // 기본: 1.2
  cursorStyle: 'block' | 'underline' | 'bar';
  cursorBlink: boolean;
  scrollback: number;            // 스크롤백 라인 수 (기본: 10000)
  theme: TerminalTheme;
  enableWebGL: boolean;          // WebGL 렌더러 사용 (기본: true)
}

// 터미널 색상 테마
export interface TerminalTheme {
  name: string;
  foreground: string;
  background: string;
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
}

// PTY 생성 옵션
export interface PtySpawnOptions {
  shell: string;
  args: string[];
  cwd: string;
  cols: number;
  rows: number;
  env: Record<string, string>;
}
```

### Rust 구조체

```rust
// src-tauri/src/terminal/models.rs

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct TerminalSession {
    pub id: String,
    pub name: String,
    pub shell_type: String,
    pub pid: Option<u32>,
    pub cwd: String,
    pub state: String,
    pub created_at: String,
    pub last_activity: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AvailableShell {
    pub shell_type: String,
    pub label: String,
    pub path: String,
    pub args: Vec<String>,
    pub available: bool,
    pub icon: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct TerminalSettings {
    pub default_shell: String,
    pub font_size: u32,
    pub font_family: String,
    pub line_height: f32,
    pub cursor_style: String,
    pub cursor_blink: bool,
    pub scrollback: u32,
    pub enable_webgl: bool,
}
```

---

## 플랫폼별 쉘 탐색

### Windows 쉘 경로

```rust
// src-tauri/src/terminal/shells.rs

use which::which;
use std::path::PathBuf;
use super::models::AvailableShell;

pub fn get_available_shells() -> Vec<AvailableShell> {
    let mut shells = Vec::new();

    // PowerShell (Windows 기본)
    if let Ok(path) = which("powershell") {
        shells.push(AvailableShell {
            shell_type: "powershell".to_string(),
            label: "PowerShell".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec!["-NoLogo".to_string()],
            available: true,
            icon: "powershell".to_string(),
        });
    }

    // PowerShell Core (pwsh)
    if let Ok(path) = which("pwsh") {
        shells.push(AvailableShell {
            shell_type: "pwsh".to_string(),
            label: "PowerShell Core".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec!["-NoLogo".to_string()],
            available: true,
            icon: "powershell".to_string(),
        });
    }

    // Command Prompt (CMD)
    if let Ok(path) = which("cmd") {
        shells.push(AvailableShell {
            shell_type: "cmd".to_string(),
            label: "Command Prompt".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec![],
            available: true,
            icon: "cmd".to_string(),
        });
    }

    // Git Bash
    let git_bash_paths = [
        r"C:\Program Files\Git\bin\bash.exe",
        r"C:\Program Files (x86)\Git\bin\bash.exe",
    ];
    for path_str in git_bash_paths {
        let path = PathBuf::from(path_str);
        if path.exists() {
            shells.push(AvailableShell {
                shell_type: "git-bash".to_string(),
                label: "Git Bash".to_string(),
                path: path.to_string_lossy().to_string(),
                args: vec!["--login".to_string(), "-i".to_string()],
                available: true,
                icon: "git".to_string(),
            });
            break;
        }
    }

    // WSL
    if let Ok(path) = which("wsl") {
        shells.push(AvailableShell {
            shell_type: "wsl".to_string(),
            label: "WSL (Default)".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec![],
            available: true,
            icon: "linux".to_string(),
        });
    }

    shells
}

// Linux/macOS 쉘
#[cfg(not(target_os = "windows"))]
pub fn get_available_shells() -> Vec<AvailableShell> {
    let mut shells = Vec::new();

    // Bash
    if let Ok(path) = which("bash") {
        shells.push(AvailableShell {
            shell_type: "bash".to_string(),
            label: "Bash".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec!["--login".to_string()],
            available: true,
            icon: "terminal".to_string(),
        });
    }

    // Zsh
    if let Ok(path) = which("zsh") {
        shells.push(AvailableShell {
            shell_type: "zsh".to_string(),
            label: "Zsh".to_string(),
            path: path.to_string_lossy().to_string(),
            args: vec!["--login".to_string()],
            available: true,
            icon: "terminal".to_string(),
        });
    }

    shells
}
```

---

## tauri-plugin-pty 연동

### Tauri 설정

```rust
// src-tauri/src/main.rs

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_pty::init())  // PTY 플러그인 등록
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_fs::init())
        .invoke_handler(tauri::generate_handler![
            get_available_shells,
            get_terminal_settings,
            save_terminal_settings,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### Frontend PTY 연결

```typescript
// src/features/terminal/hooks/useTerminal.ts

import { useEffect, useRef, useCallback } from 'react';
import { Terminal } from 'xterm';
import { FitAddon } from 'xterm-addon-fit';
import { WebglAddon } from 'xterm-addon-webgl';
import { spawn, Pty } from 'tauri-pty';

interface UseTerminalOptions {
  shellPath: string;
  args?: string[];
  cwd?: string;
  env?: Record<string, string>;
  onExit?: (exitCode: number) => void;
}

interface UseTerminalReturn {
  terminal: Terminal | null;
  fit: () => void;
  write: (data: string) => void;
  resize: (cols: number, rows: number) => void;
  kill: () => void;
}

export function useTerminal(
  containerRef: React.RefObject<HTMLDivElement>,
  options: UseTerminalOptions
): UseTerminalReturn {
  const termRef = useRef<Terminal | null>(null);
  const ptyRef = useRef<Pty | null>(null);
  const fitAddonRef = useRef<FitAddon | null>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    // xterm.js 인스턴스 생성
    const term = new Terminal({
      fontSize: 14,
      fontFamily: 'Consolas, "Cascadia Code", monospace',
      theme: {
        background: '#0d1117',
        foreground: '#f0f6fc',
        cursor: '#58a6ff',
        cursorAccent: '#0d1117',
        selection: 'rgba(56, 139, 253, 0.4)',
        black: '#484f58',
        red: '#ff7b72',
        green: '#3fb950',
        yellow: '#d29922',
        blue: '#58a6ff',
        magenta: '#bc8cff',
        cyan: '#39c5cf',
        white: '#b1bac4',
        brightBlack: '#6e7681',
        brightRed: '#ffa198',
        brightGreen: '#56d364',
        brightYellow: '#e3b341',
        brightBlue: '#79c0ff',
        brightMagenta: '#d2a8ff',
        brightCyan: '#56d4dd',
        brightWhite: '#f0f6fc',
      },
      cursorBlink: true,
      allowProposedApi: true,
      convertEol: true,
    });

    termRef.current = term;

    // Fit 애드온 (터미널 크기 자동 조절)
    const fitAddon = new FitAddon();
    fitAddonRef.current = fitAddon;
    term.loadAddon(fitAddon);

    // WebGL 렌더러 (성능 향상, Windows 권장)
    try {
      const webglAddon = new WebglAddon();
      term.loadAddon(webglAddon);

      // WebGL 컨텍스트 손실 시 폴백
      webglAddon.onContextLoss(() => {
        console.warn('WebGL context lost, disposing addon');
        webglAddon.dispose();
      });
    } catch (e) {
      console.warn('WebGL not supported, falling back to canvas renderer');
    }

    // 터미널 열기
    term.open(containerRef.current);
    fitAddon.fit();

    // PTY 생성 및 연결
    const initPty = async () => {
      try {
        const pty = await spawn(options.shellPath, options.args || [], {
          cols: term.cols,
          rows: term.rows,
          cwd: options.cwd || undefined,
          env: options.env || {},
        });

        ptyRef.current = pty;

        // PTY -> Terminal (출력)
        pty.onData((data: string) => {
          term.write(data);
        });

        // Terminal -> PTY (입력)
        term.onData((data: string) => {
          pty.write(data);
        });

        // PTY 종료 처리
        pty.onExit(({ exitCode }) => {
          term.write(`\r\n\x1b[90m[Process exited with code ${exitCode}]\x1b[0m\r\n`);
          options.onExit?.(exitCode);
        });

      } catch (error) {
        term.write(`\x1b[31mFailed to start shell: ${error}\x1b[0m\r\n`);
      }
    };

    initPty();

    // 창 크기 변경 처리
    const handleResize = () => {
      if (fitAddonRef.current && ptyRef.current) {
        fitAddonRef.current.fit();
        ptyRef.current.resize(term.cols, term.rows);
      }
    };

    window.addEventListener('resize', handleResize);

    // ResizeObserver로 컨테이너 크기 변경 감지
    const resizeObserver = new ResizeObserver(() => {
      handleResize();
    });
    resizeObserver.observe(containerRef.current);

    return () => {
      window.removeEventListener('resize', handleResize);
      resizeObserver.disconnect();
      ptyRef.current?.kill();
      term.dispose();
    };
  }, [options.shellPath]);

  const fit = useCallback(() => {
    fitAddonRef.current?.fit();
    if (termRef.current && ptyRef.current) {
      ptyRef.current.resize(termRef.current.cols, termRef.current.rows);
    }
  }, []);

  const write = useCallback((data: string) => {
    ptyRef.current?.write(data);
  }, []);

  const resize = useCallback((cols: number, rows: number) => {
    termRef.current?.resize(cols, rows);
    ptyRef.current?.resize(cols, rows);
  }, []);

  const kill = useCallback(() => {
    ptyRef.current?.kill();
  }, []);

  return {
    terminal: termRef.current,
    fit,
    write,
    resize,
    kill,
  };
}
```

---

## Tauri Commands

```rust
// src-tauri/src/terminal/commands.rs

use super::models::*;
use super::shells::get_available_shells;
use std::path::PathBuf;

#[tauri::command]
pub fn get_available_shells_cmd() -> Result<Vec<AvailableShell>, String> {
    Ok(get_available_shells())
}

#[tauri::command]
pub fn get_terminal_settings() -> Result<TerminalSettings, String> {
    let settings_path = get_settings_path();

    if settings_path.exists() {
        let content = std::fs::read_to_string(&settings_path)
            .map_err(|e| format!("Failed to read settings: {}", e))?;

        serde_json::from_str(&content)
            .map_err(|e| format!("Failed to parse settings: {}", e))
    } else {
        Ok(default_settings())
    }
}

#[tauri::command]
pub fn save_terminal_settings(settings: TerminalSettings) -> Result<bool, String> {
    let settings_path = get_settings_path();

    // 디렉토리 생성
    if let Some(parent) = settings_path.parent() {
        std::fs::create_dir_all(parent)
            .map_err(|e| format!("Failed to create settings directory: {}", e))?;
    }

    let content = serde_json::to_string_pretty(&settings)
        .map_err(|e| format!("Failed to serialize settings: {}", e))?;

    std::fs::write(&settings_path, content)
        .map_err(|e| format!("Failed to save settings: {}", e))?;

    Ok(true)
}

fn get_settings_path() -> PathBuf {
    let mut path = dirs::data_local_dir()
        .unwrap_or_else(|| PathBuf::from("."));
    path.push("devtoolkit");
    path.push("terminal_settings.json");
    path
}

fn default_settings() -> TerminalSettings {
    // 기본 쉘 결정
    let default_shell = if cfg!(target_os = "windows") {
        "powershell".to_string()
    } else if cfg!(target_os = "macos") {
        "zsh".to_string()
    } else {
        "bash".to_string()
    };

    TerminalSettings {
        default_shell,
        font_size: 14,
        font_family: "Consolas, \"Cascadia Code\", monospace".to_string(),
        line_height: 1.2,
        cursor_style: "bar".to_string(),
        cursor_blink: true,
        scrollback: 10000,
        enable_webgl: true,
    }
}
```

---

## UI 컴포넌트

### 페이지 레이아웃

```
┌─────────────────────────────────────────────────────────┐
│  Terminal Manager                        [+] [Settings] │
├─────────────────────────────────────────────────────────┤
│  [PowerShell] [Git Bash x] [WSL]         [New Tab ▼]   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  PS C:\Users\user\projects> claude                       │
│                                                          │
│  ╭─────────────────────────────────────────────────────╮ │
│  │  Welcome to Claude Code!                            │ │
│  │                                                     │ │
│  │  /help      Show available commands                 │ │
│  │  /clear     Clear conversation                      │ │
│  │                                                     │ │
│  ╰─────────────────────────────────────────────────────╯ │
│                                                          │
│  > |                                                     │
│                                                          │
├─────────────────────────────────────────────────────────┤
│  Shell: PowerShell | PID: 12345 | 120x30                │
└─────────────────────────────────────────────────────────┘
```

### 쉘 선택 드롭다운

```
┌─────────────────────────────────────────────────────────┐
│  [New Tab ▼]                                            │
│  ┌─────────────────┐                                    │
│  │ ⬢ PowerShell    │                                   │
│  │ ⬢ PowerShell 7  │                                   │
│  │ ■ Command Prompt│                                   │
│  │ ⬡ Git Bash      │                                   │
│  │ 🐧 WSL          │                                   │
│  ├─────────────────┤                                   │
│  │ ⚙ Settings...   │                                   │
│  └─────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

### React 컴포넌트 구조

```
src/features/terminal/
├── TerminalPage.tsx             # 메인 페이지
├── components/
│   ├── TerminalContainer.tsx    # 전체 터미널 컨테이너
│   ├── TerminalTabs.tsx         # 탭 바
│   ├── TerminalTab.tsx          # 개별 탭
│   ├── TerminalView.tsx         # xterm.js 렌더링 영역
│   ├── ShellSelector.tsx        # 쉘 선택 드롭다운
│   ├── TerminalSettings.tsx     # 설정 모달
│   └── TerminalStatusBar.tsx    # 하단 상태바
├── hooks/
│   ├── useTerminal.ts           # PTY 연결 훅
│   ├── useTerminalTabs.ts       # 탭 관리 훅
│   └── useTerminalSettings.ts   # 설정 관리 훅
├── stores/
│   └── terminalStore.ts         # Zustand 스토어
└── types/
    └── index.ts                 # 타입 정의
```

### useTerminalTabs 훅

```typescript
// src/features/terminal/hooks/useTerminalTabs.ts

import { useState, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import { v4 as uuidv4 } from 'uuid';
import type { TerminalSession, AvailableShell, ShellType } from '../types';

interface UseTerminalTabsReturn {
  sessions: TerminalSession[];
  activeSessionId: string | null;
  availableShells: AvailableShell[];

  createTab: (shellType?: ShellType) => void;
  closeTab: (id: string) => void;
  selectTab: (id: string) => void;
  renameTab: (id: string, name: string) => void;
  loadShells: () => Promise<void>;
}

export function useTerminalTabs(): UseTerminalTabsReturn {
  const [sessions, setSessions] = useState<TerminalSession[]>([]);
  const [activeSessionId, setActiveSessionId] = useState<string | null>(null);
  const [availableShells, setAvailableShells] = useState<AvailableShell[]>([]);

  const loadShells = useCallback(async () => {
    try {
      const shells = await invoke<AvailableShell[]>('get_available_shells_cmd');
      setAvailableShells(shells);

      // 첫 탭 자동 생성
      if (sessions.length === 0 && shells.length > 0) {
        createTab(shells[0].type as ShellType);
      }
    } catch (error) {
      console.error('Failed to load shells:', error);
    }
  }, [sessions.length]);

  const createTab = useCallback((shellType?: ShellType) => {
    const shell = shellType
      ? availableShells.find(s => s.type === shellType)
      : availableShells[0];

    if (!shell) return;

    const newSession: TerminalSession = {
      id: uuidv4(),
      name: shell.label,
      shellType: shell.type as ShellType,
      pid: null,
      cwd: '',
      state: 'connecting',
      createdAt: new Date().toISOString(),
      lastActivity: new Date().toISOString(),
    };

    setSessions(prev => [...prev, newSession]);
    setActiveSessionId(newSession.id);
  }, [availableShells]);

  const closeTab = useCallback((id: string) => {
    setSessions(prev => {
      const newSessions = prev.filter(s => s.id !== id);

      // 닫힌 탭이 활성 탭이면 다른 탭 선택
      if (activeSessionId === id && newSessions.length > 0) {
        setActiveSessionId(newSessions[newSessions.length - 1].id);
      } else if (newSessions.length === 0) {
        setActiveSessionId(null);
      }

      return newSessions;
    });
  }, [activeSessionId]);

  const selectTab = useCallback((id: string) => {
    setActiveSessionId(id);
  }, []);

  const renameTab = useCallback((id: string, name: string) => {
    setSessions(prev =>
      prev.map(s => s.id === id ? { ...s, name } : s)
    );
  }, []);

  return {
    sessions,
    activeSessionId,
    availableShells,
    createTab,
    closeTab,
    selectTab,
    renameTab,
    loadShells,
  };
}
```

---

## 기본 테마 정의

```typescript
// src/features/terminal/themes.ts

import type { TerminalTheme } from './types';

export const themes: Record<string, TerminalTheme> = {
  'github-dark': {
    name: 'GitHub Dark',
    foreground: '#f0f6fc',
    background: '#0d1117',
    cursor: '#58a6ff',
    cursorAccent: '#0d1117',
    selection: 'rgba(56, 139, 253, 0.4)',
    black: '#484f58',
    red: '#ff7b72',
    green: '#3fb950',
    yellow: '#d29922',
    blue: '#58a6ff',
    magenta: '#bc8cff',
    cyan: '#39c5cf',
    white: '#b1bac4',
    brightBlack: '#6e7681',
    brightRed: '#ffa198',
    brightGreen: '#56d364',
    brightYellow: '#e3b341',
    brightBlue: '#79c0ff',
    brightMagenta: '#d2a8ff',
    brightCyan: '#56d4dd',
    brightWhite: '#f0f6fc',
  },

  'one-dark': {
    name: 'One Dark',
    foreground: '#abb2bf',
    background: '#282c34',
    cursor: '#528bff',
    cursorAccent: '#282c34',
    selection: 'rgba(82, 139, 255, 0.3)',
    black: '#5c6370',
    red: '#e06c75',
    green: '#98c379',
    yellow: '#e5c07b',
    blue: '#61afef',
    magenta: '#c678dd',
    cyan: '#56b6c2',
    white: '#abb2bf',
    brightBlack: '#4b5263',
    brightRed: '#be5046',
    brightGreen: '#98c379',
    brightYellow: '#d19a66',
    brightBlue: '#61afef',
    brightMagenta: '#c678dd',
    brightCyan: '#56b6c2',
    brightWhite: '#ffffff',
  },

  'dracula': {
    name: 'Dracula',
    foreground: '#f8f8f2',
    background: '#282a36',
    cursor: '#f8f8f2',
    cursorAccent: '#282a36',
    selection: 'rgba(68, 71, 90, 0.5)',
    black: '#21222c',
    red: '#ff5555',
    green: '#50fa7b',
    yellow: '#f1fa8c',
    blue: '#bd93f9',
    magenta: '#ff79c6',
    cyan: '#8be9fd',
    white: '#f8f8f2',
    brightBlack: '#6272a4',
    brightRed: '#ff6e6e',
    brightGreen: '#69ff94',
    brightYellow: '#ffffa5',
    brightBlue: '#d6acff',
    brightMagenta: '#ff92df',
    brightCyan: '#a4ffff',
    brightWhite: '#ffffff',
  },
};

export const defaultTheme = themes['github-dark'];
```

---

## 테스트 케이스

### Rust 유닛 테스트

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_get_available_shells_not_empty() {
        let shells = get_available_shells();
        // 최소 하나의 쉘은 있어야 함
        assert!(!shells.is_empty());
    }

    #[test]
    fn test_default_settings() {
        let settings = default_settings();

        assert!(settings.font_size > 0);
        assert!(settings.scrollback > 0);
        assert!(!settings.font_family.is_empty());
    }

    #[test]
    fn test_settings_serialization() {
        let settings = default_settings();

        let json = serde_json::to_string(&settings).unwrap();
        let parsed: TerminalSettings = serde_json::from_str(&json).unwrap();

        assert_eq!(settings.font_size, parsed.font_size);
        assert_eq!(settings.default_shell, parsed.default_shell);
    }
}
```

### Frontend 테스트

```typescript
// src/features/terminal/__tests__/useTerminalTabs.test.ts

import { renderHook, act } from '@testing-library/react';
import { vi } from 'vitest';
import { useTerminalTabs } from '../hooks/useTerminalTabs';

vi.mock('@tauri-apps/api/core', () => ({
  invoke: vi.fn(),
}));

describe('useTerminalTabs', () => {
  it('should create a new tab', () => {
    const { result } = renderHook(() => useTerminalTabs());

    // Mock shells loaded
    act(() => {
      result.current.availableShells.push({
        type: 'powershell',
        label: 'PowerShell',
        path: 'powershell.exe',
        args: [],
        available: true,
        icon: 'powershell',
      });
    });

    act(() => {
      result.current.createTab('powershell');
    });

    expect(result.current.sessions.length).toBe(1);
    expect(result.current.activeSessionId).not.toBeNull();
  });

  it('should close a tab', () => {
    const { result } = renderHook(() => useTerminalTabs());

    // Create a tab first
    act(() => {
      result.current.createTab('powershell');
    });

    const tabId = result.current.sessions[0].id;

    act(() => {
      result.current.closeTab(tabId);
    });

    expect(result.current.sessions.length).toBe(0);
  });
});
```

---

## 보안 고려사항

1. **쉘 실행**: PTY는 사용자 권한으로 실행되며, 추가 권한 상승 없음
2. **환경변수**: API 키 등 민감 정보는 환경변수로 전달 시 주의
3. **입력 검증**: PTY 특성상 모든 입력이 쉘로 전달됨 (의도된 동작)
4. **로그 저장**: 터미널 출력 저장 시 민감 정보 노출 주의

---

## npm 패키지 의존성

```json
{
  "dependencies": {
    "xterm": "^5.3.0",
    "xterm-addon-fit": "^0.8.0",
    "xterm-addon-webgl": "^0.16.0",
    "tauri-pty": "^0.1.0"
  }
}
```

---

## Cargo.toml 의존성

```toml
[dependencies]
# 기존 의존성...

# Terminal/PTY
tauri-plugin-pty = "0.1"
which = "6"
dirs = "5"
```

---

## 참고 자료

- [tauri-plugin-pty GitHub](https://github.com/Tnze/tauri-plugin-pty)
- [xterm.js 공식 문서](https://xtermjs.org/)
- [xterm.js API 레퍼런스](https://github.com/xtermjs/xterm.js/blob/master/typings/xterm.d.ts)
- [Windows ConPTY 문서](https://docs.microsoft.com/en-us/windows/console/creating-a-pseudoconsole-session)
- [Claude Code 트러블슈팅](https://code.claude.com/docs/en/troubleshooting)
