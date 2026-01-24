# Yuumi Terminal API 레퍼런스

> Tauri Commands & TypeScript 타입 정의

## 개요

Yuumi Terminal의 Frontend-Backend 통신은 Tauri Commands를 통해 이루어집니다.

```typescript
// Frontend에서 Backend 호출
import { invoke } from '@tauri-apps/api/core';

const result = await invoke<ReturnType>('command_name', { arg1, arg2 });
```

---

## 1. PTY 서비스 API

터미널 세션 생성 및 관리

### create_pty_session

PTY 세션 생성

**Rust:**
```rust
#[tauri::command]
pub async fn create_pty_session(
    shell: String,
    cwd: Option<String>,
    cols: u16,
    rows: u16
) -> Result<String, AppError>  // session_id 반환
```

**TypeScript:**
```typescript
interface PtySessionOptions {
  shell: string;        // "powershell", "bash", "zsh" 등
  cwd?: string;         // 시작 디렉토리
  cols: number;         // 터미널 열 수
  rows: number;         // 터미널 행 수
}

// 사용
const sessionId = await invoke<string>('create_pty_session', {
  shell: 'powershell',
  cwd: 'C:\\Users\\user\\projects',
  cols: 120,
  rows: 30
});
```

---

### write_to_pty

PTY에 데이터 전송

**Rust:**
```rust
#[tauri::command]
pub async fn write_to_pty(session_id: String, data: Vec<u8>) -> Result<(), AppError>
```

**TypeScript:**
```typescript
// 사용
await invoke('write_to_pty', {
  sessionId: 'session-uuid',
  data: new TextEncoder().encode('ls -la\n')
});
```

---

### resize_pty

PTY 크기 변경

**Rust:**
```rust
#[tauri::command]
pub async fn resize_pty(session_id: String, cols: u16, rows: u16) -> Result<(), AppError>
```

**TypeScript:**
```typescript
// 사용
await invoke('resize_pty', {
  sessionId: 'session-uuid',
  cols: 150,
  rows: 40
});
```

---

### close_pty_session

PTY 세션 종료

**Rust:**
```rust
#[tauri::command]
pub async fn close_pty_session(session_id: String) -> Result<(), AppError>
```

**TypeScript:**
```typescript
// 사용
await invoke('close_pty_session', { sessionId: 'session-uuid' });
```

---

### get_available_shells

시스템에서 사용 가능한 쉘 목록 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_available_shells() -> Result<Vec<AvailableShell>, AppError>
```

**TypeScript:**
```typescript
interface AvailableShell {
  id: string;            // "powershell", "bash" 등
  name: string;          // "PowerShell", "Git Bash" 등
  path: string;          // 실행 파일 경로
  args: string[];        // 시작 인수
  available: boolean;    // 사용 가능 여부
  icon: string;          // 아이콘 식별자
}

// 사용
const shells = await invoke<AvailableShell[]>('get_available_shells');
```

---

## 2. SSH 서비스 API

SSH 연결 관리

### ssh_connect

SSH 연결 생성

**Rust:**
```rust
#[tauri::command]
pub async fn ssh_connect(config: SshConnectionConfig) -> Result<String, AppError>
```

**TypeScript:**
```typescript
interface SshConnectionConfig {
  id?: string;           // 저장된 연결 ID (새 연결 시 생략)
  name: string;
  host: string;
  port: number;
  username: string;
  authMethod: 'password' | 'key' | 'agent';
  password?: string;
  privateKeyPath?: string;
  passphrase?: string;
  jumpHost?: string;     // 점프 호스트 연결 ID
}

// 사용
const sessionId = await invoke<string>('ssh_connect', {
  config: {
    name: 'Production Server',
    host: '192.168.1.100',
    port: 22,
    username: 'admin',
    authMethod: 'key',
    privateKeyPath: '~/.ssh/id_rsa'
  }
});
```

---

### ssh_disconnect

SSH 연결 종료

**Rust:**
```rust
#[tauri::command]
pub async fn ssh_disconnect(session_id: String) -> Result<(), AppError>
```

---

### get_saved_connections

저장된 SSH 연결 목록 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_saved_connections() -> Result<Vec<SavedConnection>, AppError>
```

**TypeScript:**
```typescript
interface SavedConnection {
  id: string;
  name: string;
  host: string;
  port: number;
  username: string;
  authMethod: 'password' | 'key' | 'agent';
  folderId?: string;
  lastConnectedAt?: string;
  tags?: string[];
}

// 사용
const connections = await invoke<SavedConnection[]>('get_saved_connections');
```

---

### save_connection

SSH 연결 저장

**Rust:**
```rust
#[tauri::command]
pub fn save_connection(connection: SavedConnection) -> Result<String, AppError>
```

---

### delete_connection

저장된 연결 삭제

**Rust:**
```rust
#[tauri::command]
pub fn delete_connection(id: String) -> Result<(), AppError>
```

---

## 3. SFTP API

파일 전송 기능

### sftp_list_directory

디렉토리 목록 조회

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_list_directory(
    session_id: String,
    path: String
) -> Result<Vec<SftpEntry>, AppError>
```

**TypeScript:**
```typescript
interface SftpEntry {
  name: string;
  path: string;
  isDirectory: boolean;
  size: number;
  modifiedAt: string;
  permissions: string;
  owner: string;
  group: string;
}

// 사용
const entries = await invoke<SftpEntry[]>('sftp_list_directory', {
  sessionId: 'ssh-session-uuid',
  path: '/home/user'
});
```

---

### sftp_download

파일 다운로드

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_download(
    session_id: String,
    remote_path: String,
    local_path: String
) -> Result<(), AppError>
```

---

### sftp_upload

파일 업로드

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_upload(
    session_id: String,
    local_path: String,
    remote_path: String
) -> Result<(), AppError>
```

---

### sftp_delete

파일/폴더 삭제

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_delete(
    session_id: String,
    path: String,
    recursive: bool
) -> Result<(), AppError>
```

---

### sftp_rename

파일/폴더 이름 변경

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_rename(
    session_id: String,
    old_path: String,
    new_path: String
) -> Result<(), AppError>
```

---

### sftp_mkdir

디렉토리 생성

**Rust:**
```rust
#[tauri::command]
pub async fn sftp_mkdir(session_id: String, path: String) -> Result<(), AppError>
```

---

## 4. 포트 포워딩 API

### create_port_forward

포트 포워딩 생성

**Rust:**
```rust
#[tauri::command]
pub async fn create_port_forward(
    session_id: String,
    config: PortForwardConfig
) -> Result<String, AppError>
```

**TypeScript:**
```typescript
interface PortForwardConfig {
  type: 'local' | 'remote' | 'dynamic';
  localPort: number;
  remoteHost?: string;   // dynamic 타입에서는 생략
  remotePort?: number;   // dynamic 타입에서는 생략
}

// 로컬 포워딩: localhost:8080 -> remote:3306
const forwardId = await invoke<string>('create_port_forward', {
  sessionId: 'ssh-session-uuid',
  config: {
    type: 'local',
    localPort: 8080,
    remoteHost: 'db.internal',
    remotePort: 3306
  }
});

// 다이나믹 (SOCKS 프록시)
const socksId = await invoke<string>('create_port_forward', {
  sessionId: 'ssh-session-uuid',
  config: {
    type: 'dynamic',
    localPort: 1080
  }
});
```

---

### close_port_forward

포트 포워딩 종료

**Rust:**
```rust
#[tauri::command]
pub async fn close_port_forward(forward_id: String) -> Result<(), AppError>
```

---

### get_active_port_forwards

활성 포트 포워딩 목록

**Rust:**
```rust
#[tauri::command]
pub fn get_active_port_forwards(session_id: String) -> Result<Vec<ActivePortForward>, AppError>
```

**TypeScript:**
```typescript
interface ActivePortForward {
  id: string;
  type: 'local' | 'remote' | 'dynamic';
  localPort: number;
  remoteHost?: string;
  remotePort?: number;
  bytesTransferred: number;
}
```

---

## 5. 세션 관리 API

### get_profiles

프로필 목록 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_profiles() -> Result<Vec<Profile>, AppError>
```

**TypeScript:**
```typescript
interface Profile {
  id: string;
  name: string;
  type: 'local' | 'ssh';
  shellType?: string;        // 로컬 프로필
  sshConnectionId?: string;  // SSH 프로필
  startupCommand?: string;
  workingDirectory?: string;
  environmentVariables?: Record<string, string>;
  colorScheme?: string;
  fontSize?: number;
  fontFamily?: string;
}

// 사용
const profiles = await invoke<Profile[]>('get_profiles');
```

---

### save_profile

프로필 저장

**Rust:**
```rust
#[tauri::command]
pub fn save_profile(profile: Profile) -> Result<String, AppError>
```

---

### delete_profile

프로필 삭제

**Rust:**
```rust
#[tauri::command]
pub fn delete_profile(id: String) -> Result<(), AppError>
```

---

### save_session_state

세션 상태 저장 (앱 종료 시)

**Rust:**
```rust
#[tauri::command]
pub fn save_session_state(state: SessionState) -> Result<(), AppError>
```

**TypeScript:**
```typescript
interface SessionState {
  tabs: TabState[];
  activeTabId: string;
  windowState: WindowState;
}

interface TabState {
  id: string;
  profileId: string;
  title: string;
  scrollback?: string;  // 옵션: 스크롤백 버퍼 저장
}

interface WindowState {
  width: number;
  height: number;
  x: number;
  y: number;
  isMaximized: boolean;
}
```

---

### restore_session_state

세션 상태 복원 (앱 시작 시)

**Rust:**
```rust
#[tauri::command]
pub fn restore_session_state() -> Result<Option<SessionState>, AppError>
```

---

## 6. Snippets API

### get_snippets

스니펫 목록 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_snippets() -> Result<Vec<Snippet>, AppError>
```

**TypeScript:**
```typescript
interface Snippet {
  id: string;
  name: string;
  description?: string;
  command: string;
  folderId?: string;
  variables: SnippetVariable[];
  tags?: string[];
  shortcut?: string;
  runCount: number;
  lastRunAt?: string;
  createdAt: string;
  updatedAt: string;
}

interface SnippetVariable {
  name: string;
  description?: string;
  defaultValue?: string;
  type: 'text' | 'select' | 'password';
  options?: string[];
}

// 사용
const snippets = await invoke<Snippet[]>('get_snippets');
```

---

### save_snippet

스니펫 저장

**Rust:**
```rust
#[tauri::command]
pub fn save_snippet(snippet: Snippet) -> Result<String, AppError>
```

---

### delete_snippet

스니펫 삭제

**Rust:**
```rust
#[tauri::command]
pub fn delete_snippet(id: String) -> Result<(), AppError>
```

---

### get_snippet_folders

스니펫 폴더 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_snippet_folders() -> Result<Vec<SnippetFolder>, AppError>
```

**TypeScript:**
```typescript
interface SnippetFolder {
  id: string;
  name: string;
  parentId?: string;
  icon?: string;
  color?: string;
  order: number;
}
```

---

### export_snippets

스니펫 내보내기

**Rust:**
```rust
#[tauri::command]
pub fn export_snippets(ids: Vec<String>) -> Result<String, AppError>  // JSON 반환
```

---

### import_snippets

스니펫 가져오기

**Rust:**
```rust
#[tauri::command]
pub fn import_snippets(json: String) -> Result<Vec<String>, AppError>  // 가져온 ID 목록
```

---

## 7. 브로드캐스트 API

### set_broadcast_state

브로드캐스트 상태 설정

**Rust:**
```rust
#[tauri::command]
pub fn set_broadcast_state(state: BroadcastState) -> Result<(), AppError>
```

**TypeScript:**
```typescript
interface BroadcastState {
  enabled: boolean;
  targetTabIds: string[];
  sourceTabId: string;
  pausedTabIds: string[];
}

// 사용
await invoke('set_broadcast_state', {
  state: {
    enabled: true,
    targetTabIds: ['tab-1', 'tab-2', 'tab-3'],
    sourceTabId: 'tab-1',
    pausedTabIds: []
  }
});
```

---

### get_broadcast_state

브로드캐스트 상태 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_broadcast_state() -> BroadcastState
```

---

### broadcast_input

브로드캐스트 입력 전송

**Rust:**
```rust
#[tauri::command]
pub fn broadcast_input(data: Vec<u8>, target_ids: Vec<String>) -> Result<(), AppError>
```

---

## 8. Quick Terminal API

### register_global_shortcut

글로벌 단축키 등록

**Rust:**
```rust
#[tauri::command]
pub fn register_global_shortcut(shortcut: String) -> Result<(), AppError>
```

**TypeScript:**
```typescript
// 사용
await invoke('register_global_shortcut', { shortcut: 'Ctrl+`' });
```

---

### unregister_global_shortcut

글로벌 단축키 해제

**Rust:**
```rust
#[tauri::command]
pub fn unregister_global_shortcut(shortcut: String) -> Result<(), AppError>
```

---

### toggle_quick_terminal

Quick Terminal 토글

**Rust:**
```rust
#[tauri::command]
pub fn toggle_quick_terminal() -> Result<(), AppError>
```

---

## 9. 설정 API

### get_settings

전체 설정 조회

**Rust:**
```rust
#[tauri::command]
pub fn get_settings() -> Result<Settings, AppError>
```

**TypeScript:**
```typescript
interface Settings {
  terminal: TerminalSettings;
  appearance: AppearanceSettings;
  shortcuts: ShortcutSettings;
  quickTerminal: QuickTerminalSettings;
  broadcast: BroadcastSettings;
}

interface TerminalSettings {
  defaultShell: string;
  fontSize: number;
  fontFamily: string;
  lineHeight: number;
  cursorStyle: 'block' | 'underline' | 'bar';
  cursorBlink: boolean;
  scrollback: number;
  enableWebGL: boolean;
  copyOnSelect: boolean;
  rightClickPaste: boolean;
}

interface AppearanceSettings {
  theme: 'light' | 'dark' | 'system';
  colorScheme: string;
  customColorSchemes: ColorScheme[];
  accentColor: string;
  windowOpacity: number;
  blurBackground: boolean;
}

interface ColorScheme {
  name: string;
  foreground: string;
  background: string;
  cursor: string;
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

interface QuickTerminalSettings {
  enabled: boolean;
  shortcut: string;
  width: number;        // 0-100 (%)
  height: number;       // 0-100 (%)
  position: 'top' | 'bottom';
  animation: 'slide' | 'fade' | 'none';
  hideOnFocusLoss: boolean;
}

interface BroadcastSettings {
  defaultTargets: 'all' | 'ssh-only' | 'none';
  inputDelay: number;
  confirmDangerousCommands: boolean;
  highlightTargets: boolean;
  showBroadcastIndicator: boolean;
}
```

---

### save_settings

설정 저장

**Rust:**
```rust
#[tauri::command]
pub fn save_settings(settings: Settings) -> Result<(), AppError>
```

---

### export_settings

설정 내보내기

**Rust:**
```rust
#[tauri::command]
pub fn export_settings() -> Result<String, AppError>  // JSON
```

---

### import_settings

설정 가져오기

**Rust:**
```rust
#[tauri::command]
pub fn import_settings(json: String) -> Result<(), AppError>
```

---

## Event API

Backend에서 Frontend로 이벤트 전송

### pty-data

PTY 데이터 수신

**Backend (Rust):**
```rust
app_handle.emit("pty-data", PtyDataPayload { session_id, data })?;
```

**Frontend (TypeScript):**
```typescript
interface PtyDataPayload {
  sessionId: string;
  data: number[];  // byte array
}

const unlisten = await listen<PtyDataPayload>('pty-data', (event) => {
  const { sessionId, data } = event.payload;
  const text = new TextDecoder().decode(new Uint8Array(data));
  terminal.write(text);
});
```

---

### pty-exit

PTY 세션 종료

```typescript
interface PtyExitPayload {
  sessionId: string;
  exitCode: number;
}

await listen<PtyExitPayload>('pty-exit', (event) => {
  console.log(`Session ${event.payload.sessionId} exited with code ${event.payload.exitCode}`);
});
```

---

### ssh-connected

SSH 연결 완료

```typescript
interface SshConnectedPayload {
  sessionId: string;
  host: string;
}

await listen<SshConnectedPayload>('ssh-connected', (event) => {
  showNotification(`Connected to ${event.payload.host}`);
});
```

---

### ssh-disconnected

SSH 연결 해제

```typescript
interface SshDisconnectedPayload {
  sessionId: string;
  reason: string;
}
```

---

### sftp-progress

SFTP 전송 진행률

```typescript
interface SftpProgressPayload {
  transferId: string;
  fileName: string;
  bytesTransferred: number;
  totalBytes: number;
  speed: number;  // bytes per second
}

await listen<SftpProgressPayload>('sftp-progress', (event) => {
  const percent = (event.payload.bytesTransferred / event.payload.totalBytes) * 100;
  updateProgressBar(event.payload.transferId, percent);
});
```

---

### quick-terminal-toggle

Quick Terminal 토글 이벤트

```typescript
await listen('quick-terminal-toggle', () => {
  toggleQuickTerminalVisibility();
});
```

---

## 공통 타입

### AppError

모든 API에서 사용하는 에러 타입

**TypeScript:**
```typescript
interface AppError {
  type: 'PtyError' | 'SshError' | 'SftpError' | 'ConfigError' |
        'FileNotFound' | 'PermissionDenied' | 'ConnectionFailed' |
        'AuthenticationFailed' | 'Timeout' | 'Unknown';
  message: string;
  details?: string;
}
```

**에러 처리 예시:**
```typescript
try {
  const sessionId = await invoke('ssh_connect', { config });
} catch (error) {
  const appError = error as AppError;

  switch (appError.type) {
    case 'AuthenticationFailed':
      showAuthError('인증에 실패했습니다. 비밀번호나 키를 확인해주세요.');
      break;
    case 'ConnectionFailed':
      showConnectionError(`연결 실패: ${appError.message}`);
      break;
    case 'Timeout':
      showTimeoutError('연결 시간이 초과되었습니다.');
      break;
    default:
      showGenericError(appError.message);
  }
}
```

---

## API 호출 유틸리티

재사용 가능한 API 호출 래퍼:

```typescript
// src/utils/api.ts
import { invoke } from '@tauri-apps/api/core';
import type { AppError } from '../types/api';

export async function safeInvoke<T>(
  command: string,
  args?: Record<string, unknown>
): Promise<{ data: T | null; error: AppError | null }> {
  try {
    const data = await invoke<T>(command, args);
    return { data, error: null };
  } catch (err) {
    return { data: null, error: err as AppError };
  }
}

// 사용 예시
const { data: sessionId, error } = await safeInvoke<string>('create_pty_session', {
  shell: 'powershell',
  cols: 120,
  rows: 30
});

if (error) {
  showError(error.message);
} else {
  openNewTab(sessionId);
}
```

---

## 데이터 저장 위치

| 플랫폼 | 경로 |
|--------|------|
| Windows | `%APPDATA%\yuumi\` |
| macOS | `~/Library/Application Support/yuumi/` |
| Linux | `~/.config/yuumi/` |

### 파일 구조

```
yuumi/
├── settings.json       # 전체 설정
├── connections.json    # 저장된 SSH 연결
├── profiles.json       # 프로필
├── snippets.json       # 스니펫
├── session-state.json  # 마지막 세션 상태
└── known_hosts         # SSH known hosts
```
