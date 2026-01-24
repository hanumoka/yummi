# SSH/SFTP 클라이언트 스펙

## 개요

MobaXterm 수준의 SSH/SFTP 통합 클라이언트 기능 정의

---

## 1. SSH 연결 관리자

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SSH-01 | 연결 저장 | 호스트/포트/사용자 저장 | P0 |
| SSH-02 | 폴더 구조 | 연결을 폴더로 그룹화 | P0 |
| SSH-03 | 빠른 연결 | 주소창에서 바로 연결 | P0 |
| SSH-04 | 검색 | 연결 목록 검색 | P1 |
| SSH-05 | 가져오기 | PuTTY, MobaXterm 세션 가져오기 | P2 |
| SSH-06 | 내보내기 | 연결 목록 내보내기 | P2 |

### UI 디자인

```
┌─────────────────────────────────┐
│ 연결 관리자              [+] [≡]│
├─────────────────────────────────┤
│ 🔍 검색...                      │
├─────────────────────────────────┤
│ 📁 Production                   │
│   ├── 🖥️ web-1                  │
│   ├── 🖥️ web-2                  │
│   └── 🗄️ db-master              │
│ 📁 Development                  │
│   └── 🖥️ dev-server             │
│ 📁 Personal                     │
│   └── 🖥️ raspberry-pi           │
├─────────────────────────────────┤
│ 최근 연결                       │
│   └── 🕐 web-1 (2분 전)         │
└─────────────────────────────────┘
```

### 데이터 모델

```typescript
interface SSHConnection {
  id: string;
  name: string;
  folderId?: string;

  // 연결 정보
  host: string;
  port: number;           // 기본 22
  username: string;

  // 인증
  authType: 'password' | 'key' | 'agent';
  password?: string;      // 암호화 저장
  privateKeyPath?: string;
  passphrase?: string;    // 암호화 저장

  // 고급 설정
  jumpHost?: string;      // 점프 호스트 연결 ID
  localForwards?: PortForward[];
  remoteForwards?: PortForward[];
  dynamicForward?: number;  // SOCKS 프록시 포트

  // 터미널 설정
  startupCommand?: string;
  keepAliveInterval?: number;

  // 메타
  icon?: string;
  color?: string;
  lastConnected?: Date;
  createdAt: Date;
  updatedAt: Date;
}

interface SSHFolder {
  id: string;
  name: string;
  parentId?: string;
  order: number;
}

interface PortForward {
  localPort: number;
  remoteHost: string;
  remotePort: number;
}
```

---

## 2. 인증

### 지원 인증 방식

| 방식 | 설명 | 우선순위 |
|------|------|----------|
| 비밀번호 | 일반 비밀번호 인증 | P0 |
| SSH 키 | RSA, ED25519, ECDSA 키 | P0 |
| SSH Agent | 시스템 SSH Agent | P1 |
| 키보드 인터랙티브 | 2FA, OTP 등 | P1 |

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| AUTH-01 | 비밀번호 저장 | 암호화하여 저장 (옵션) | P0 |
| AUTH-02 | 키 파일 선택 | 파일 다이얼로그로 선택 | P0 |
| AUTH-03 | 키 생성 | 앱 내에서 SSH 키 생성 | P2 |
| AUTH-04 | Agent 포워딩 | SSH Agent 포워딩 | P1 |
| AUTH-05 | Pageant 지원 | Windows Pageant 지원 | P1 |

### 보안

- 비밀번호/키 패스프레이즈: OS 키체인 또는 AES-256 암호화 저장
- 마스터 패스워드 옵션

```typescript
interface SecureStorage {
  // OS 키체인 사용 (Windows Credential Manager, macOS Keychain)
  setSecret(key: string, value: string): Promise<void>;
  getSecret(key: string): Promise<string | null>;
  deleteSecret(key: string): Promise<void>;
}
```

---

## 3. 점프 호스트 (ProxyJump)

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| JUMP-01 | 단일 점프 | 하나의 점프 호스트 | P0 |
| JUMP-02 | 다중 점프 | 체인 점프 (A → B → C) | P1 |
| JUMP-03 | 점프 호스트 선택 | 저장된 연결에서 선택 | P0 |

### 연결 흐름

```
┌────────────┐     ┌────────────┐     ┌────────────┐
│   Client   │ ──→ │ Jump Host  │ ──→ │   Target   │
│  (Yuumi)   │     │  (Bastion) │     │  (Server)  │
└────────────┘     └────────────┘     └────────────┘
```

---

## 4. 포트 포워딩

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| FWD-01 | 로컬 포워딩 | -L (로컬 → 리모트) | P0 |
| FWD-02 | 리모트 포워딩 | -R (리모트 → 로컬) | P1 |
| FWD-03 | 다이나믹 포워딩 | -D (SOCKS 프록시) | P1 |
| FWD-04 | 실시간 추가 | 연결 중 포워딩 추가 | P2 |
| FWD-05 | 포워딩 목록 | 활성 포워딩 목록 표시 | P1 |

### UI 디자인

```
┌─────────────────────────────────────────────┐
│ 포트 포워딩 설정                             │
├─────────────────────────────────────────────┤
│ 로컬 포워딩 (Local → Remote)                │
│ ┌───────────────────────────────────────┐   │
│ │ Local 3306 → db.internal:3306    [×]  │   │
│ │ Local 6379 → redis.internal:6379 [×]  │   │
│ └───────────────────────────────────────┘   │
│                              [+ 추가]       │
├─────────────────────────────────────────────┤
│ 다이나믹 포워딩 (SOCKS Proxy)               │
│ ☐ 활성화  포트: [1080]                      │
└─────────────────────────────────────────────┘
```

---

## 5. SFTP 파일 브라우저

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SFTP-01 | 자동 열기 | SSH 연결 시 SFTP 브라우저 자동 표시 | P0 |
| SFTP-02 | 파일 목록 | 디렉토리 내용 표시 | P0 |
| SFTP-03 | 다운로드 | 파일/폴더 다운로드 | P0 |
| SFTP-04 | 업로드 | 파일/폴더 업로드 | P0 |
| SFTP-05 | 드래그앤드롭 | 드래그앤드롭 전송 | P0 |
| SFTP-06 | 진행률 | 전송 진행률 표시 | P0 |
| SFTP-07 | 이어받기 | 중단된 전송 재개 | P2 |
| SFTP-08 | 편집 | 원격 파일 편집 | P1 |
| SFTP-09 | 권한 변경 | chmod 지원 | P1 |
| SFTP-10 | 숨김 파일 | 숨김 파일 표시 토글 | P1 |

### UI 디자인

```
┌───────────────────────────────────────────────┐
│ SFTP: server-1                          [×]   │
├───────────────────────────────────────────────┤
│ 📂 /home/user/project                   [↑]   │
├───────────────────────────────────────────────┤
│ 이름              크기      수정일            │
│ ─────────────────────────────────────────────│
│ 📁 ..                                         │
│ 📁 node_modules   -        2024-01-20        │
│ 📁 src            -        2024-01-21        │
│ 📄 package.json   2.1 KB   2024-01-21        │
│ 📄 README.md      1.5 KB   2024-01-20        │
├───────────────────────────────────────────────┤
│ [업로드] [다운로드] [새 폴더] [삭제] [새로고침]│
└───────────────────────────────────────────────┘

┌───────────────────────────────────────────────┐
│ 전송 중                                  [×]  │
├───────────────────────────────────────────────┤
│ ↓ project.zip                                 │
│   [████████████░░░░░░░░] 62% - 12.3 MB/s     │
│   남은 시간: 약 2분                           │
│                                    [취소]     │
└───────────────────────────────────────────────┘
```

### 데이터 모델

```typescript
interface SftpEntry {
  name: string;
  path: string;
  type: 'file' | 'directory' | 'symlink';
  size: number;
  permissions: string;      // "rwxr-xr-x"
  owner: string;
  group: string;
  modifiedAt: Date;
}

interface TransferJob {
  id: string;
  type: 'upload' | 'download';
  localPath: string;
  remotePath: string;
  totalBytes: number;
  transferredBytes: number;
  status: 'pending' | 'running' | 'paused' | 'completed' | 'failed';
  error?: string;
}
```

---

## 6. 터미널-SFTP 연동

### 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SYNC-01 | 디렉토리 동기화 | 터미널 cd → SFTP 이동 | P1 |
| SYNC-02 | 파일 열기 | SFTP에서 파일 → 터미널에서 편집 | P1 |
| SYNC-03 | 빠른 업로드 | 터미널에 파일 드래그 → 업로드 | P1 |

---

## Tauri Commands

### SSH 연결

```rust
#[tauri::command]
async fn ssh_connect(connection: SSHConnection) -> Result<String, String>;  // 연결 ID 반환

#[tauri::command]
async fn ssh_disconnect(connection_id: String) -> Result<(), String>;

#[tauri::command]
async fn ssh_write(connection_id: String, data: Vec<u8>) -> Result<(), String>;

#[tauri::command]
async fn ssh_resize(connection_id: String, cols: u16, rows: u16) -> Result<(), String>;

// SSH 출력은 이벤트로 전송
// Event: "ssh-output" { connection_id: String, data: Vec<u8> }
// Event: "ssh-disconnected" { connection_id: String, reason: String }
```

### 연결 관리

```rust
#[tauri::command]
fn save_connection(connection: SSHConnection) -> Result<String, String>;

#[tauri::command]
fn get_connections() -> Vec<SSHConnection>;

#[tauri::command]
fn delete_connection(id: String) -> Result<(), String>;

#[tauri::command]
fn save_folder(folder: SSHFolder) -> Result<String, String>;

#[tauri::command]
fn get_folders() -> Vec<SSHFolder>;
```

### SFTP

```rust
#[tauri::command]
async fn sftp_list(connection_id: String, path: String) -> Result<Vec<SftpEntry>, String>;

#[tauri::command]
async fn sftp_download(connection_id: String, remote_path: String, local_path: String) -> Result<String, String>;  // Job ID

#[tauri::command]
async fn sftp_upload(connection_id: String, local_path: String, remote_path: String) -> Result<String, String>;  // Job ID

#[tauri::command]
async fn sftp_mkdir(connection_id: String, path: String) -> Result<(), String>;

#[tauri::command]
async fn sftp_delete(connection_id: String, path: String) -> Result<(), String>;

#[tauri::command]
async fn sftp_rename(connection_id: String, old_path: String, new_path: String) -> Result<(), String>;

#[tauri::command]
async fn sftp_chmod(connection_id: String, path: String, mode: u32) -> Result<(), String>;

// 전송 이벤트
// Event: "sftp-transfer-progress" { job_id: String, transferred: u64, total: u64 }
// Event: "sftp-transfer-complete" { job_id: String }
// Event: "sftp-transfer-error" { job_id: String, error: String }
```

---

## Rust 크레이트

### SSH 구현: russh

```toml
[dependencies]
russh = "0.42"
russh-keys = "0.42"
russh-sftp = "0.42"
```

### 대안: ssh2

```toml
[dependencies]
ssh2 = "0.9"
```

### 비교

| 항목 | russh | ssh2 |
|------|-------|------|
| 언어 | Pure Rust | libssh2 바인딩 |
| 비동기 | Tokio 네이티브 | 동기 (블로킹) |
| 의존성 | 적음 | OpenSSL 필요 |
| 성숙도 | 비교적 새로움 | 안정적 |

**권장: russh** (Tauri의 비동기 모델과 잘 맞음)
