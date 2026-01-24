# DevToolkit Rust 크레이트 가이드

> 프로젝트에서 사용할 Rust 라이브러리 정리

## Cargo.toml 전체 구성

```toml
[package]
name = "devtoolkit"
version = "0.1.0"
description = "A system-level developer toolkit"
authors = ["Your Name"]
edition = "2021"

[build-dependencies]
tauri-build = { version = "2", features = [] }

[dependencies]
# Tauri Core
tauri = { version = "2", features = ["devtools"] }
tauri-plugin-shell = "2"
tauri-plugin-fs = "2"
tauri-plugin-dialog = "2"

# 직렬화
serde = { version = "1", features = ["derive"] }
serde_json = "1"

# 비동기 런타임
tokio = { version = "1", features = ["full"] }

# Docker API
bollard = "0.16"

# 환경변수 파싱
dotenvy = "0.15"

# 에러 처리
thiserror = "1"
anyhow = "1"

# 로깅
log = "0.4"
env_logger = "0.10"

# Terminal/PTY
tauri-plugin-pty = "0.1"
which = "6"
dirs = "5"

# 권한 상승 (선택)
# elevated-command = "1"

[features]
default = ["custom-protocol"]
custom-protocol = ["tauri/custom-protocol"]
devtools = ["tauri/devtools"]
```

---

## 핵심 크레이트

### 1. Tauri & 플러그인

#### tauri

Tauri 프레임워크 핵심 크레이트

```toml
tauri = { version = "2", features = ["devtools"] }
```

**주요 기능:**
- `#[tauri::command]` 매크로
- State 관리
- Event 시스템
- Window 관리

**사용 예시:**
```rust
use tauri::{Manager, State};

#[tauri::command]
fn greet(name: &str, state: State<AppState>) -> String {
    format!("Hello, {}!", name)
}
```

#### tauri-plugin-shell

시스템 명령 실행 플러그인

```toml
tauri-plugin-shell = "2"
```

**필요한 기능:** Port Manager (netstat, ss, lsof 실행)

**설정 (capabilities/default.json):**
```json
{
  "permissions": [
    "shell:allow-execute"
  ]
}
```

**사용 예시:**
```rust
use std::process::Command;

let output = Command::new("netstat")
    .args(["-ano"])
    .output()
    .expect("Failed to execute command");
```

#### tauri-plugin-fs

파일 시스템 접근 플러그인

```toml
tauri-plugin-fs = "2"
```

**필요한 기능:** Hosts Manager, Env Manager

**설정:**
```json
{
  "permissions": [
    "fs:allow-read",
    "fs:allow-write",
    {
      "identifier": "fs:scope",
      "allow": ["$HOME/**", "$APPDATA/**"]
    }
  ]
}
```

#### tauri-plugin-dialog

시스템 다이얼로그 플러그인

```toml
tauri-plugin-dialog = "2"
```

**필요한 기능:** 파일 선택, 확인 다이얼로그

---

### 2. 직렬화 (Serialization)

#### serde

Rust의 표준 직렬화/역직렬화 프레임워크

```toml
serde = { version = "1", features = ["derive"] }
```

**사용 예시:**
```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone)]
pub struct PortInfo {
    pub port: u16,
    pub pid: u32,
    pub process_name: String,
    pub protocol: String,
}
```

#### serde_json

JSON 직렬화/역직렬화

```toml
serde_json = "1"
```

**사용 예시:**
```rust
use serde_json;

// 구조체 → JSON
let json = serde_json::to_string(&port_info)?;

// JSON → 구조체
let port_info: PortInfo = serde_json::from_str(&json)?;
```

---

### 3. 비동기 런타임

#### tokio

Rust 비동기 런타임 (Tauri 내부에서도 사용)

```toml
tokio = { version = "1", features = ["full"] }
```

**필요한 기능:** Docker API 통신, 비동기 파일 I/O

**사용 예시:**
```rust
#[tauri::command]
async fn fetch_containers() -> Result<Vec<Container>, String> {
    // 비동기 Docker API 호출
    let containers = docker.list_containers(None).await
        .map_err(|e| e.to_string())?;
    Ok(containers)
}
```

---

### 4. Docker API

#### bollard

Docker Engine API 클라이언트 (가장 활발하게 유지보수됨)

```toml
bollard = "0.16"
```

**특징:**
- Docker API 1.49 지원
- 비동기 (tokio 기반)
- Unix socket & Named pipe 지원
- 타입 안전

**연결 예시:**
```rust
use bollard::Docker;

// Unix socket (Linux/macOS)
let docker = Docker::connect_with_socket_defaults()?;

// Windows named pipe
#[cfg(target_os = "windows")]
let docker = Docker::connect_with_named_pipe_defaults()?;
```

**컨테이너 목록 조회:**
```rust
use bollard::container::ListContainersOptions;

async fn list_containers(docker: &Docker) -> Result<Vec<ContainerInfo>, String> {
    let options = Some(ListContainersOptions::<String> {
        all: true,
        ..Default::default()
    });

    let containers = docker.list_containers(options).await
        .map_err(|e| e.to_string())?;

    Ok(containers.into_iter().map(|c| ContainerInfo {
        id: c.id.unwrap_or_default(),
        name: c.names.unwrap_or_default().join(", "),
        image: c.image.unwrap_or_default(),
        state: c.state.unwrap_or_default(),
        status: c.status.unwrap_or_default(),
    }).collect())
}
```

**컨테이너 제어:**
```rust
// 시작
docker.start_container::<String>(&container_id, None).await?;

// 정지
docker.stop_container(&container_id, None).await?;

// 재시작
docker.restart_container(&container_id, None).await?;

// 로그 조회
use bollard::container::LogsOptions;
use futures_util::stream::StreamExt;

let options = Some(LogsOptions::<String> {
    stdout: true,
    stderr: true,
    tail: "100".to_string(),
    ..Default::default()
});

let mut logs = docker.logs(&container_id, options);
while let Some(log) = logs.next().await {
    println!("{:?}", log?);
}
```

---

### 5. 환경변수 파싱

#### dotenvy

.env 파일 파싱 (dotenv의 유지보수되는 포크)

```toml
dotenvy = "0.15"
```

**특징:**
- 환경변수 수정 없이 파싱만 가능
- 파일 직접 읽기 지원
- 주석, 따옴표 처리

**사용 예시:**
```rust
use dotenvy;
use std::collections::HashMap;

// 파일에서 직접 파싱 (환경변수 수정 없음)
fn parse_env_file(path: &str) -> Result<HashMap<String, String>, String> {
    let content = std::fs::read_to_string(path)
        .map_err(|e| e.to_string())?;

    let mut vars = HashMap::new();

    for line in content.lines() {
        let line = line.trim();

        // 주석이나 빈 줄 스킵
        if line.is_empty() || line.starts_with('#') {
            continue;
        }

        // KEY=VALUE 파싱
        if let Some((key, value)) = line.split_once('=') {
            let key = key.trim().to_string();
            let value = value.trim()
                .trim_matches('"')
                .trim_matches('\'')
                .to_string();
            vars.insert(key, value);
        }
    }

    Ok(vars)
}
```

**Iterator API 사용:**
```rust
use dotenvy::from_path_iter;

fn parse_env_file(path: &str) -> Result<HashMap<String, String>, String> {
    let iter = from_path_iter(path)
        .map_err(|e| e.to_string())?;

    let mut vars = HashMap::new();
    for item in iter {
        let (key, value) = item.map_err(|e| e.to_string())?;
        vars.insert(key, value);
    }

    Ok(vars)
}
```

---

### 6. 에러 처리

#### thiserror

커스텀 에러 타입 정의

```toml
thiserror = "1"
```

**사용 예시:**
```rust
use thiserror::Error;
use serde::Serialize;

#[derive(Error, Debug, Serialize)]
pub enum AppError {
    #[error("Command execution failed: {0}")]
    CommandFailed(String),

    #[error("File not found: {0}")]
    FileNotFound(String),

    #[error("Permission denied: {0}")]
    PermissionDenied(String),

    #[error("Parse error: {0}")]
    ParseError(String),

    #[error("Docker error: {0}")]
    DockerError(String),

    #[error("Unknown error: {0}")]
    Unknown(String),
}

// From 구현으로 자동 변환
impl From<std::io::Error> for AppError {
    fn from(err: std::io::Error) -> Self {
        AppError::FileNotFound(err.to_string())
    }
}
```

#### anyhow

간편한 에러 처리 (프로토타이핑에 유용)

```toml
anyhow = "1"
```

**사용 예시:**
```rust
use anyhow::{Context, Result};

fn read_file(path: &str) -> Result<String> {
    std::fs::read_to_string(path)
        .context(format!("Failed to read file: {}", path))
}
```

---

### 7. 로깅

#### log + env_logger

표준 로깅 인터페이스

```toml
log = "0.4"
env_logger = "0.10"
```

**초기화:**
```rust
fn main() {
    env_logger::init();

    log::info!("Application started");
    log::debug!("Debug info");
    log::error!("Error occurred");
}
```

**실행:**
```bash
RUST_LOG=debug cargo tauri dev
```

---

### 8. 권한 상승 (선택)

#### elevated-command

관리자 권한으로 명령 실행

```toml
elevated-command = "1"
```

**플랫폼별 동작:**
- Windows: UAC 프롬프트
- Linux: pkexec
- macOS: osascript

**사용 예시:**
```rust
use elevated_command::Command;

fn write_hosts_elevated(content: &str) -> Result<(), String> {
    let hosts_path = if cfg!(target_os = "windows") {
        r"C:\Windows\System32\drivers\etc\hosts"
    } else {
        "/etc/hosts"
    };

    // 임시 파일에 내용 저장
    let temp_path = "/tmp/hosts_temp";
    std::fs::write(temp_path, content).map_err(|e| e.to_string())?;

    // 관리자 권한으로 복사
    let status = if cfg!(target_os = "windows") {
        Command::new("cmd")
            .args(["/C", "copy", temp_path, hosts_path])
            .status()
    } else {
        Command::new("cp")
            .args([temp_path, hosts_path])
            .status()
    };

    status.map_err(|e| e.to_string())?;
    Ok(())
}
```

---

### 9. Terminal/PTY

#### tauri-plugin-pty

Tauri 애플리케이션에 터미널 에뮬레이터 내장을 위한 PTY 플러그인

```toml
tauri-plugin-pty = "0.1"
```

**특징:**
- xterm.js와 직접 연동
- Windows ConPTY 지원
- Linux/macOS pty 지원
- 비동기 데이터 스트리밍

**설정 (src-tauri/src/main.rs):**
```rust
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_pty::init())  // PTY 플러그인 등록
        // 기타 플러그인...
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**Frontend 연동 (npm):**
```bash
npm install tauri-pty xterm xterm-addon-fit xterm-addon-webgl
```

**사용 예시:**
```typescript
import { spawn } from 'tauri-pty';
import { Terminal } from 'xterm';

const term = new Terminal();
const pty = await spawn('powershell', ['-NoLogo'], {
  cols: term.cols,
  rows: term.rows,
});

// PTY -> Terminal
pty.onData((data) => term.write(data));

// Terminal -> PTY
term.onData((data) => pty.write(data));

// 창 크기 변경
pty.resize(newCols, newRows);

// 종료
pty.kill();
```

#### which

쉘 실행 파일 경로 탐색

```toml
which = "6"
```

**특징:**
- PATH 환경변수에서 실행 파일 검색
- 크로스 플랫폼 지원
- 여러 결과 반환 가능

**사용 예시:**
```rust
use which::which;

fn get_available_shells() -> Vec<String> {
    let mut shells = Vec::new();

    // PowerShell 찾기
    if let Ok(path) = which("powershell") {
        shells.push(path.to_string_lossy().to_string());
    }

    // Git Bash 찾기
    if let Ok(path) = which("bash") {
        shells.push(path.to_string_lossy().to_string());
    }

    // WSL 찾기
    if let Ok(path) = which("wsl") {
        shells.push(path.to_string_lossy().to_string());
    }

    shells
}
```

#### dirs

사용자 디렉토리 경로 가져오기

```toml
dirs = "5"
```

**특징:**
- 크로스 플랫폼 사용자 디렉토리 경로
- XDG Base Directory Specification 준수 (Linux)
- Known Folders API 사용 (Windows)

**사용 예시:**
```rust
use dirs;
use std::path::PathBuf;

fn get_settings_path() -> PathBuf {
    let mut path = dirs::data_local_dir()
        .unwrap_or_else(|| PathBuf::from("."));
    path.push("devtoolkit");
    path.push("terminal_settings.json");
    path
}

fn get_home_dir() -> Option<PathBuf> {
    dirs::home_dir()
}

// 플랫폼별 경로 예시:
// Windows: C:\Users\<user>\AppData\Local\devtoolkit\
// Linux: ~/.local/share/devtoolkit/
// macOS: ~/Library/Application Support/devtoolkit/
```

---

## 유틸리티 크레이트

### regex

정규표현식 (출력 파싱에 유용)

```toml
regex = "1"
```

**사용 예시:**
```rust
use regex::Regex;

fn parse_netstat_line(line: &str) -> Option<PortInfo> {
    // TCP    0.0.0.0:3000    0.0.0.0:0    LISTENING    1234
    let re = Regex::new(r"TCP\s+[\d.]+:(\d+)\s+[\d.]+:\d+\s+LISTENING\s+(\d+)").ok()?;

    let caps = re.captures(line)?;
    Some(PortInfo {
        port: caps[1].parse().ok()?,
        pid: caps[2].parse().ok()?,
        ..Default::default()
    })
}
```

### chrono

날짜/시간 처리

```toml
chrono = { version = "0.4", features = ["serde"] }
```

**사용 예시:**
```rust
use chrono::{DateTime, Local};

#[derive(Serialize)]
pub struct HostsBackup {
    pub filename: String,
    pub created_at: DateTime<Local>,
}

let backup = HostsBackup {
    filename: format!("hosts_backup_{}.txt", Local::now().format("%Y%m%d_%H%M%S")),
    created_at: Local::now(),
};
```

### uuid

UUID 생성

```toml
uuid = { version = "1", features = ["v4", "serde"] }
```

**사용 예시:**
```rust
use uuid::Uuid;

let id = Uuid::new_v4().to_string();
```

---

## 크레이트 버전 관리

### 버전 확인

```bash
# 설치된 크레이트 버전 확인
cargo tree

# 특정 크레이트 검색
cargo tree -p bollard

# 업데이트 가능한 크레이트 확인
cargo outdated  # cargo-outdated 설치 필요
```

### 업데이트

```bash
# Cargo.lock 업데이트
cargo update

# 특정 크레이트만
cargo update -p bollard
```

---

## 참고 자료

- [crates.io](https://crates.io/) - Rust 패키지 레지스트리
- [docs.rs](https://docs.rs/) - 크레이트 문서
- [Tauri Plugins](https://v2.tauri.app/plugin/)
- [Bollard Documentation](https://docs.rs/bollard)
- [Serde Documentation](https://serde.rs/)
