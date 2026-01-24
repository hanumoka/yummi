# 세션 관리 스펙

## 개요

터미널 세션의 저장, 복원, 프로필 관리 기능 정의

---

## 1. 프로필

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| PROF-01 | 프로필 생성 | 새 프로필 생성 | P0 |
| PROF-02 | 프로필 편집 | 기존 프로필 수정 | P0 |
| PROF-03 | 프로필 삭제 | 프로필 삭제 | P0 |
| PROF-04 | 기본 프로필 | 기본 프로필 지정 | P0 |
| PROF-05 | 프로필 복제 | 기존 프로필 복제 | P1 |

### 프로필 설정 항목

```typescript
interface Profile {
  id: string;
  name: string;

  // 셸 설정
  shell: string;              // 셸 경로
  shellArgs?: string[];       // 셸 인자
  cwd?: string;               // 시작 디렉토리
  env?: Record<string, string>;  // 환경변수

  // 외관
  colorScheme: string;        // 테마 ID
  font: string;               // 폰트 이름
  fontSize: number;           // 폰트 크기
  lineHeight: number;         // 줄 높이
  cursorStyle: 'block' | 'underline' | 'bar';
  cursorBlink: boolean;

  // 동작
  scrollbackLines: number;    // 스크롤백 라인 수
  copyOnSelect: boolean;      // 선택 시 자동 복사
  rightClickPaste: boolean;   // 우클릭 붙여넣기

  // 아이콘
  icon?: string;

  // 메타
  isDefault: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

### UI 디자인

```
┌─────────────────────────────────────────────────┐
│ 프로필 설정                                     │
├─────────────────────────────────────────────────┤
│ [프로필 목록]              [프로필 상세]        │
│ ┌─────────────────┐       ┌─────────────────┐  │
│ │ ★ PowerShell    │       │ 이름: PowerShell│  │
│ │   Git Bash      │       │                 │  │
│ │   WSL Ubuntu    │       │ 셸 설정         │  │
│ │   SSH Default   │       │ ─────────────── │  │
│ │                 │       │ 경로: pwsh.exe  │  │
│ │ [+ 새 프로필]   │       │ 인자: -NoLogo   │  │
│ └─────────────────┘       │ 시작: ~         │  │
│                           │                 │  │
│                           │ 외관            │  │
│                           │ ─────────────── │  │
│                           │ 테마: One Dark  │  │
│                           │ 폰트: JetBrains │  │
│                           │ 크기: 14        │  │
│                           └─────────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## 2. 세션 저장/복원

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SESS-01 | 자동 저장 | 앱 종료 시 세션 상태 저장 | P0 |
| SESS-02 | 자동 복원 | 앱 시작 시 세션 복원 | P0 |
| SESS-03 | 레이아웃 복원 | 탭/분할 레이아웃 복원 | P0 |
| SESS-04 | SSH 재연결 | SSH 세션 자동 재연결 | P1 |
| SESS-05 | 히스토리 복원 | 스크롤백 버퍼 복원 (옵션) | P2 |
| SESS-06 | 명명된 세션 | 세션에 이름 지정 | P1 |
| SESS-07 | 세션 내보내기 | 세션 설정 내보내기 | P2 |

### 세션 데이터 구조

```typescript
interface Session {
  id: string;
  name?: string;

  // 창 상태
  window: {
    x: number;
    y: number;
    width: number;
    height: number;
    isMaximized: boolean;
  };

  // 탭 목록
  tabs: TabState[];
  activeTabIndex: number;

  // 메타
  savedAt: Date;
}

interface TabState {
  id: string;
  title: string;
  type: 'local' | 'ssh';

  // 로컬 탭
  profileId?: string;
  cwd?: string;

  // SSH 탭
  connectionId?: string;

  // 분할 레이아웃
  layout: PaneLayout;

  // 히스토리 (옵션)
  scrollback?: string;
}
```

### 저장 위치

| 플랫폼 | 경로 |
|--------|------|
| Windows | `%APPDATA%\yuumi\sessions\` |
| macOS | `~/Library/Application Support/yuumi/sessions/` |
| Linux | `~/.config/yuumi/sessions/` |

---

## 3. 세션 영속성

### 시작 동작 옵션

```typescript
type StartupBehavior =
  | 'restore'       // 이전 세션 복원
  | 'new'           // 새 창으로 시작
  | 'ask';          // 매번 물어보기
```

### 설정 UI

```
┌─────────────────────────────────────────────────┐
│ 시작 설정                                       │
├─────────────────────────────────────────────────┤
│ 시작 시 동작:                                   │
│   ○ 이전 세션 복원                              │
│   ○ 새 창으로 시작                              │
│   ○ 매번 물어보기                               │
│                                                 │
│ 복원 옵션:                                      │
│   ☑ 탭 레이아웃 복원                            │
│   ☑ SSH 연결 자동 재연결                        │
│   ☐ 스크롤백 히스토리 복원                      │
└─────────────────────────────────────────────────┘
```

---

## 4. Quick Connect

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| QC-01 | 최근 연결 | 최근 연결 목록 표시 | P0 |
| QC-02 | 즐겨찾기 | 자주 쓰는 연결 즐겨찾기 | P1 |
| QC-03 | 빠른 연결 | 주소 입력으로 바로 연결 | P0 |
| QC-04 | 연결 히스토리 | 연결 히스토리 관리 | P1 |

### UI 디자인

```
새 탭 버튼 클릭 시:
┌─────────────────────────────────────────────────┐
│ 새 연결                                         │
├─────────────────────────────────────────────────┤
│ 🔍 user@host 또는 프로필 이름...                │
├─────────────────────────────────────────────────┤
│ 프로필                                          │
│   🖥️ PowerShell                                 │
│   🐧 WSL Ubuntu                                 │
│   📦 Git Bash                                   │
├─────────────────────────────────────────────────┤
│ 최근 연결                                       │
│   ⭐ web-server-1        (user@192.168.1.10)   │
│   🕐 db-server           (admin@192.168.1.20)  │
│   🕐 dev-server          (dev@10.0.0.5)        │
├─────────────────────────────────────────────────┤
│ SSH 연결 관리자...                              │
└─────────────────────────────────────────────────┘
```

### Quick Connect 문법

```
# SSH 연결
user@host
user@host:port
ssh://user@host:port

# 저장된 연결
connection-name

# 프로필
profile:PowerShell
```

---

## 5. Workspace (고급)

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| WS-01 | 워크스페이스 저장 | 전체 환경 저장 | P2 |
| WS-02 | 워크스페이스 로드 | 저장된 환경 로드 | P2 |
| WS-03 | 워크스페이스 공유 | 워크스페이스 내보내기/가져오기 | P2 |

### 데이터 구조

```typescript
interface Workspace {
  id: string;
  name: string;
  description?: string;

  // 세션 정보
  session: Session;

  // 연결 정보 포함 (SSH 비밀번호 제외)
  connections: SSHConnection[];

  // 스니펫 포함
  snippets: Snippet[];

  // 메타
  createdAt: Date;
  updatedAt: Date;
}
```

---

## Tauri Commands

### 프로필

```rust
#[tauri::command]
fn get_profiles() -> Vec<Profile>;

#[tauri::command]
fn save_profile(profile: Profile) -> Result<String, String>;

#[tauri::command]
fn delete_profile(id: String) -> Result<(), String>;

#[tauri::command]
fn set_default_profile(id: String) -> Result<(), String>;
```

### 세션

```rust
#[tauri::command]
fn save_session(session: Session) -> Result<(), String>;

#[tauri::command]
fn get_last_session() -> Option<Session>;

#[tauri::command]
fn get_recent_connections(limit: usize) -> Vec<RecentConnection>;

#[tauri::command]
fn add_to_favorites(connection_id: String) -> Result<(), String>;

#[tauri::command]
fn remove_from_favorites(connection_id: String) -> Result<(), String>;
```

### 설정

```rust
#[tauri::command]
fn get_settings() -> AppSettings;

#[tauri::command]
fn save_settings(settings: AppSettings) -> Result<(), String>;
```

---

## 설정 파일 구조

### 전체 설정 (settings.json)

```json
{
  "startup": {
    "behavior": "restore",
    "restoreLayout": true,
    "restoreSSH": true,
    "restoreScrollback": false
  },
  "appearance": {
    "theme": "dark",
    "colorScheme": "one-dark",
    "font": "JetBrains Mono",
    "fontSize": 14
  },
  "terminal": {
    "scrollbackLines": 10000,
    "copyOnSelect": false,
    "rightClickPaste": true
  },
  "ssh": {
    "keepAliveInterval": 60,
    "compression": true
  },
  "shortcuts": {
    "newTab": "Ctrl+T",
    "closeTab": "Ctrl+W",
    "splitHorizontal": "Ctrl+Shift+H",
    "splitVertical": "Ctrl+Shift+V"
  }
}
```

### 연결 목록 (connections.json)

```json
{
  "folders": [...],
  "connections": [...],
  "favorites": ["conn-id-1", "conn-id-2"]
}
```

### 프로필 (profiles.json)

```json
{
  "profiles": [...],
  "defaultProfileId": "profile-id"
}
```
