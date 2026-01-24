# Docker Dashboard 기능 명세서

> Docker 컨테이너 및 이미지 시각적 관리 도구

## 개요

Docker Dashboard는 Docker Engine과 연결하여 컨테이너, 이미지, 볼륨, 네트워크를 GUI로 관리하는 기능입니다. Docker Desktop의 가벼운 대안으로, 개발자가 자주 사용하는 핵심 기능에 집중합니다.

**지원 플랫폼:**
- Windows: Docker Desktop / WSL2
- Linux: Docker Engine
- macOS: Docker Desktop

---

## 요구사항

### 기능 요구사항

| ID | 기능 | 설명 | MVP |
|----|------|------|-----|
| **컨테이너** ||||
| D-01 | 컨테이너 목록 | 모든 컨테이너 목록 표시 (실행 중/정지) | ✅ |
| D-02 | 컨테이너 시작 | 정지된 컨테이너 시작 | ✅ |
| D-03 | 컨테이너 정지 | 실행 중인 컨테이너 정지 | ✅ |
| D-04 | 컨테이너 재시작 | 컨테이너 재시작 | ✅ |
| D-05 | 컨테이너 삭제 | 컨테이너 삭제 | ✅ |
| D-06 | 컨테이너 로그 | 실시간 로그 스트리밍 | ✅ |
| D-07 | 컨테이너 상세 | 환경변수, 포트, 볼륨 등 상세 정보 | ✅ |
| D-08 | 컨테이너 실행 | 이미지로 새 컨테이너 실행 | ⬜ |
| D-09 | 터미널 접속 | 컨테이너 내 쉘 실행 | ⬜ |
| **이미지** ||||
| D-10 | 이미지 목록 | 로컬 이미지 목록 표시 | ✅ |
| D-11 | 이미지 삭제 | 이미지 삭제 | ✅ |
| D-12 | 이미지 Pull | 레지스트리에서 이미지 다운로드 | ⬜ |
| D-13 | 이미지 태그 | 이미지 태그 변경 | ⬜ |
| **시스템** ||||
| D-14 | 연결 상태 | Docker Engine 연결 상태 표시 | ✅ |
| D-15 | 시스템 정보 | Docker 버전, 리소스 사용량 | ✅ |
| D-16 | 정리(Prune) | 미사용 리소스 정리 | ⬜ |
| **볼륨/네트워크** ||||
| D-17 | 볼륨 목록 | 볼륨 목록 및 삭제 | ⬜ |
| D-18 | 네트워크 목록 | 네트워크 목록 및 삭제 | ⬜ |

### 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| 연결 | Docker Engine API 직접 통신 |
| 지연 | 목록 갱신 1초 이내 |
| 로그 | 최대 10,000줄 버퍼링 |
| 스트리밍 | 로그 실시간 스트리밍 지원 |

---

## 데이터 모델

### TypeScript 인터페이스

```typescript
// src/types/docker.ts

// Docker 연결 상태
export interface DockerStatus {
  connected: boolean;
  version: string | null;
  apiVersion: string | null;
  os: string | null;
  arch: string | null;
  error: string | null;
}

// 컨테이너 정보
export interface ContainerInfo {
  id: string;                   // 64자 해시
  shortId: string;              // 12자 축약
  name: string;                 // 컨테이너 이름
  image: string;                // 이미지 이름:태그
  imageId: string;              // 이미지 ID
  state: ContainerState;
  status: string;               // "Up 2 hours", "Exited (0) 5 minutes ago"
  created: string;              // ISO 8601
  ports: PortMapping[];
  mounts: Mount[];
  networks: string[];
  labels: Record<string, string>;
}

export type ContainerState = 'running' | 'exited' | 'paused' | 'created' | 'restarting' | 'dead';

// 포트 매핑
export interface PortMapping {
  privatePort: number;          // 컨테이너 내부 포트
  publicPort: number | null;    // 호스트 포트 (없을 수 있음)
  type: 'tcp' | 'udp';
  ip: string | null;            // 바인딩 IP
}

// 마운트 정보
export interface Mount {
  type: 'bind' | 'volume' | 'tmpfs';
  source: string;               // 호스트 경로 또는 볼륨 이름
  destination: string;          // 컨테이너 내 경로
  mode: string;                 // "rw", "ro"
}

// 컨테이너 상세 정보
export interface ContainerDetail extends ContainerInfo {
  env: string[];                // 환경변수 목록
  cmd: string[];                // 실행 명령
  entrypoint: string[];
  workingDir: string;
  hostname: string;
  restartPolicy: string;
  platform: string | null;
  memoryLimit: number | null;   // bytes
  cpuLimit: number | null;      // nano CPUs
}

// 로그 엔트리
export interface LogEntry {
  timestamp: string;
  stream: 'stdout' | 'stderr';
  message: string;
}

// 이미지 정보
export interface ImageInfo {
  id: string;
  shortId: string;
  repoTags: string[];           // ["nginx:latest", "nginx:1.21"]
  repoDigests: string[];
  created: string;
  size: number;                 // bytes
  virtualSize: number;
  labels: Record<string, string>;
  containers: number;           // 이 이미지를 사용하는 컨테이너 수
}

// 볼륨 정보
export interface VolumeInfo {
  name: string;
  driver: string;
  mountpoint: string;
  created: string;
  labels: Record<string, string>;
  usageData: {
    size: number;
    refCount: number;           // 참조하는 컨테이너 수
  } | null;
}

// 네트워크 정보
export interface NetworkInfo {
  id: string;
  name: string;
  driver: string;               // "bridge", "host", "overlay"
  scope: string;                // "local", "swarm"
  ipam: {
    driver: string;
    config: { subnet: string; gateway: string }[];
  };
  containers: string[];         // 연결된 컨테이너 ID 목록
}

// 시스템 정보
export interface DockerSystemInfo {
  containers: number;
  containersRunning: number;
  containersPaused: number;
  containersStopped: number;
  images: number;
  memoryTotal: number;
  cpus: number;
  serverVersion: string;
  operatingSystem: string;
  architecture: string;
}

// 컨테이너 액션
export type ContainerAction = 'start' | 'stop' | 'restart' | 'pause' | 'unpause' | 'remove';

// 이미지 액션
export type ImageAction = 'remove' | 'tag' | 'push';
```

### Rust 구조체

```rust
// src-tauri/src/docker/models.rs

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct DockerStatus {
    pub connected: bool,
    pub version: Option<String>,
    pub api_version: Option<String>,
    pub os: Option<String>,
    pub arch: Option<String>,
    pub error: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ContainerInfo {
    pub id: String,
    pub short_id: String,
    pub name: String,
    pub image: String,
    pub image_id: String,
    pub state: String,
    pub status: String,
    pub created: String,
    pub ports: Vec<PortMapping>,
    pub mounts: Vec<Mount>,
    pub networks: Vec<String>,
    pub labels: std::collections::HashMap<String, String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct PortMapping {
    pub private_port: u16,
    pub public_port: Option<u16>,
    #[serde(rename = "type")]
    pub port_type: String,
    pub ip: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct Mount {
    #[serde(rename = "type")]
    pub mount_type: String,
    pub source: String,
    pub destination: String,
    pub mode: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ContainerDetail {
    #[serde(flatten)]
    pub info: ContainerInfo,
    pub env: Vec<String>,
    pub cmd: Vec<String>,
    pub entrypoint: Vec<String>,
    pub working_dir: String,
    pub hostname: String,
    pub restart_policy: String,
    pub platform: Option<String>,
    pub memory_limit: Option<u64>,
    pub cpu_limit: Option<u64>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct LogEntry {
    pub timestamp: String,
    pub stream: String,
    pub message: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ImageInfo {
    pub id: String,
    pub short_id: String,
    pub repo_tags: Vec<String>,
    pub repo_digests: Vec<String>,
    pub created: String,
    pub size: u64,
    pub virtual_size: u64,
    pub labels: std::collections::HashMap<String, String>,
    pub containers: i32,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct VolumeInfo {
    pub name: String,
    pub driver: String,
    pub mountpoint: String,
    pub created: String,
    pub labels: std::collections::HashMap<String, String>,
    pub usage_data: Option<VolumeUsageData>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct VolumeUsageData {
    pub size: i64,
    pub ref_count: i64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct DockerSystemInfo {
    pub containers: i32,
    pub containers_running: i32,
    pub containers_paused: i32,
    pub containers_stopped: i32,
    pub images: i32,
    pub memory_total: u64,
    pub cpus: i32,
    pub server_version: String,
    pub operating_system: String,
    pub architecture: String,
}
```

---

## Docker API 연결

### bollard 크레이트 사용

```rust
// src-tauri/src/docker/client.rs

use bollard::Docker;
use std::sync::Arc;
use tokio::sync::Mutex;

pub struct DockerClient {
    client: Arc<Mutex<Option<Docker>>>,
}

impl DockerClient {
    pub fn new() -> Self {
        Self {
            client: Arc::new(Mutex::new(None)),
        }
    }

    pub async fn connect(&self) -> Result<(), String> {
        let docker = Self::create_client()?;

        // 연결 테스트
        docker.ping().await
            .map_err(|e| format!("Failed to connect to Docker: {}", e))?;

        let mut client = self.client.lock().await;
        *client = Some(docker);

        Ok(())
    }

    fn create_client() -> Result<Docker, String> {
        #[cfg(target_os = "windows")]
        {
            // Windows: Named Pipe
            Docker::connect_with_named_pipe_defaults()
                .map_err(|e| format!("Failed to connect via named pipe: {}", e))
        }

        #[cfg(target_os = "linux")]
        {
            // Linux: Unix Socket
            Docker::connect_with_socket_defaults()
                .map_err(|e| format!("Failed to connect via socket: {}", e))
        }

        #[cfg(target_os = "macos")]
        {
            // macOS: Unix Socket (Docker Desktop)
            Docker::connect_with_socket_defaults()
                .map_err(|e| format!("Failed to connect via socket: {}", e))
        }
    }

    pub async fn get_client(&self) -> Result<Docker, String> {
        let client = self.client.lock().await;
        client.clone()
            .ok_or_else(|| "Docker client not connected".to_string())
    }

    pub async fn is_connected(&self) -> bool {
        let client = self.client.lock().await;
        if let Some(docker) = client.as_ref() {
            docker.ping().await.is_ok()
        } else {
            false
        }
    }
}

// Tauri State로 관리
use tauri::Manager;

pub fn init_docker_client(app: &tauri::App) {
    let client = DockerClient::new();
    app.manage(client);
}
```

---

## 컨테이너 관리

### 목록 조회

```rust
// src-tauri/src/docker/containers.rs

use super::client::DockerClient;
use super::models::*;
use bollard::container::{ListContainersOptions, InspectContainerOptions};
use bollard::models::ContainerSummary;
use chrono::{DateTime, Utc};
use tauri::State;

pub async fn list_containers_impl(
    docker: &DockerClient,
    all: bool
) -> Result<Vec<ContainerInfo>, String> {
    let client = docker.get_client().await?;

    let options = Some(ListContainersOptions::<String> {
        all,
        ..Default::default()
    });

    let containers = client.list_containers(options).await
        .map_err(|e| format!("Failed to list containers: {}", e))?;

    let result: Vec<ContainerInfo> = containers
        .into_iter()
        .map(|c| convert_container_summary(c))
        .collect();

    Ok(result)
}

fn convert_container_summary(summary: ContainerSummary) -> ContainerInfo {
    let id = summary.id.unwrap_or_default();

    ContainerInfo {
        id: id.clone(),
        short_id: id.chars().take(12).collect(),
        name: summary.names
            .unwrap_or_default()
            .first()
            .map(|n| n.trim_start_matches('/').to_string())
            .unwrap_or_default(),
        image: summary.image.unwrap_or_default(),
        image_id: summary.image_id.unwrap_or_default(),
        state: summary.state.unwrap_or_default(),
        status: summary.status.unwrap_or_default(),
        created: summary.created
            .map(|ts| DateTime::from_timestamp(ts, 0)
                .map(|dt| dt.to_rfc3339())
                .unwrap_or_default())
            .unwrap_or_default(),
        ports: summary.ports
            .unwrap_or_default()
            .into_iter()
            .map(|p| PortMapping {
                private_port: p.private_port,
                public_port: p.public_port,
                port_type: p.typ.map(|t| format!("{:?}", t).to_lowercase()).unwrap_or_else(|| "tcp".to_string()),
                ip: p.ip,
            })
            .collect(),
        mounts: summary.mounts
            .unwrap_or_default()
            .into_iter()
            .map(|m| Mount {
                mount_type: m.typ.map(|t| format!("{:?}", t).to_lowercase()).unwrap_or_default(),
                source: m.source.unwrap_or_default(),
                destination: m.destination.unwrap_or_default(),
                mode: m.mode.unwrap_or_default(),
            })
            .collect(),
        networks: summary.network_settings
            .and_then(|ns| ns.networks)
            .map(|n| n.keys().cloned().collect())
            .unwrap_or_default(),
        labels: summary.labels.unwrap_or_default(),
    }
}
```

### 컨테이너 제어

```rust
// src-tauri/src/docker/containers.rs (continued)

use bollard::container::{
    StartContainerOptions, StopContainerOptions,
    RestartContainerOptions, RemoveContainerOptions,
    PauseContainerOptions, UnpauseContainerOptions,
};

pub async fn container_action_impl(
    docker: &DockerClient,
    container_id: &str,
    action: &str
) -> Result<bool, String> {
    let client = docker.get_client().await?;

    match action {
        "start" => {
            client.start_container(container_id, None::<StartContainerOptions<String>>).await
                .map_err(|e| format!("Failed to start container: {}", e))?;
        }
        "stop" => {
            let options = StopContainerOptions { t: 10 }; // 10초 타임아웃
            client.stop_container(container_id, Some(options)).await
                .map_err(|e| format!("Failed to stop container: {}", e))?;
        }
        "restart" => {
            let options = RestartContainerOptions { t: 10 };
            client.restart_container(container_id, Some(options)).await
                .map_err(|e| format!("Failed to restart container: {}", e))?;
        }
        "pause" => {
            client.pause_container(container_id).await
                .map_err(|e| format!("Failed to pause container: {}", e))?;
        }
        "unpause" => {
            client.unpause_container(container_id).await
                .map_err(|e| format!("Failed to unpause container: {}", e))?;
        }
        "remove" => {
            let options = RemoveContainerOptions {
                force: true,
                ..Default::default()
            };
            client.remove_container(container_id, Some(options)).await
                .map_err(|e| format!("Failed to remove container: {}", e))?;
        }
        _ => return Err(format!("Unknown action: {}", action)),
    }

    Ok(true)
}
```

### 컨테이너 상세 정보

```rust
// src-tauri/src/docker/containers.rs (continued)

pub async fn inspect_container_impl(
    docker: &DockerClient,
    container_id: &str
) -> Result<ContainerDetail, String> {
    let client = docker.get_client().await?;

    let inspect = client.inspect_container(container_id, None).await
        .map_err(|e| format!("Failed to inspect container: {}", e))?;

    let config = inspect.config.unwrap_or_default();
    let host_config = inspect.host_config.unwrap_or_default();

    // 기본 정보 (목록에서 가져오는 것과 유사)
    let containers = list_containers_impl(docker, true).await?;
    let base_info = containers.into_iter()
        .find(|c| c.id == container_id || c.short_id == container_id)
        .ok_or_else(|| "Container not found".to_string())?;

    Ok(ContainerDetail {
        info: base_info,
        env: config.env.unwrap_or_default(),
        cmd: config.cmd.unwrap_or_default(),
        entrypoint: config.entrypoint.unwrap_or_default(),
        working_dir: config.working_dir.unwrap_or_default(),
        hostname: config.hostname.unwrap_or_default(),
        restart_policy: host_config.restart_policy
            .map(|rp| rp.name.map(|n| format!("{:?}", n)).unwrap_or_default())
            .unwrap_or_default(),
        platform: inspect.platform,
        memory_limit: host_config.memory,
        cpu_limit: host_config.nano_cpus,
    })
}
```

### 컨테이너 로그

```rust
// src-tauri/src/docker/logs.rs

use super::client::DockerClient;
use super::models::LogEntry;
use bollard::container::LogsOptions;
use futures_util::StreamExt;

pub async fn get_container_logs_impl(
    docker: &DockerClient,
    container_id: &str,
    tail: Option<u32>
) -> Result<Vec<LogEntry>, String> {
    let client = docker.get_client().await?;

    let options = Some(LogsOptions::<String> {
        stdout: true,
        stderr: true,
        timestamps: true,
        tail: tail.map(|t| t.to_string()).unwrap_or_else(|| "100".to_string()),
        ..Default::default()
    });

    let mut logs_stream = client.logs(container_id, options);
    let mut logs = Vec::new();

    while let Some(log_result) = logs_stream.next().await {
        match log_result {
            Ok(log_output) => {
                let (stream, message) = match log_output {
                    bollard::container::LogOutput::StdOut { message } => ("stdout", message),
                    bollard::container::LogOutput::StdErr { message } => ("stderr", message),
                    _ => continue,
                };

                let message_str = String::from_utf8_lossy(&message).to_string();

                // 타임스탬프 파싱 (형식: "2024-01-15T10:30:00.123456789Z message")
                let (timestamp, msg) = if let Some(space_pos) = message_str.find(' ') {
                    let ts = &message_str[..space_pos];
                    let msg = &message_str[space_pos + 1..];
                    (ts.to_string(), msg.to_string())
                } else {
                    (String::new(), message_str)
                };

                logs.push(LogEntry {
                    timestamp,
                    stream: stream.to_string(),
                    message: msg.trim_end().to_string(),
                });
            }
            Err(e) => {
                return Err(format!("Failed to read logs: {}", e));
            }
        }
    }

    Ok(logs)
}

// 실시간 로그 스트리밍 (이벤트로 전송)
pub async fn stream_container_logs(
    docker: &DockerClient,
    container_id: &str,
    app_handle: tauri::AppHandle
) -> Result<(), String> {
    let client = docker.get_client().await?;

    let options = Some(LogsOptions::<String> {
        stdout: true,
        stderr: true,
        timestamps: true,
        follow: true,
        tail: "50".to_string(),
        ..Default::default()
    });

    let mut logs_stream = client.logs(container_id, options);

    while let Some(log_result) = logs_stream.next().await {
        match log_result {
            Ok(log_output) => {
                let (stream, message) = match log_output {
                    bollard::container::LogOutput::StdOut { message } => ("stdout", message),
                    bollard::container::LogOutput::StdErr { message } => ("stderr", message),
                    _ => continue,
                };

                let message_str = String::from_utf8_lossy(&message).to_string();

                let (timestamp, msg) = if let Some(space_pos) = message_str.find(' ') {
                    let ts = &message_str[..space_pos];
                    let msg = &message_str[space_pos + 1..];
                    (ts.to_string(), msg.to_string())
                } else {
                    (String::new(), message_str)
                };

                let entry = LogEntry {
                    timestamp,
                    stream: stream.to_string(),
                    message: msg.trim_end().to_string(),
                };

                // Frontend로 이벤트 전송
                let _ = app_handle.emit("container-log", &entry);
            }
            Err(_) => break,
        }
    }

    Ok(())
}
```

---

## 이미지 관리

```rust
// src-tauri/src/docker/images.rs

use super::client::DockerClient;
use super::models::ImageInfo;
use bollard::image::{ListImagesOptions, RemoveImageOptions};

pub async fn list_images_impl(docker: &DockerClient) -> Result<Vec<ImageInfo>, String> {
    let client = docker.get_client().await?;

    let options = Some(ListImagesOptions::<String> {
        all: true,
        ..Default::default()
    });

    let images = client.list_images(options).await
        .map_err(|e| format!("Failed to list images: {}", e))?;

    let result: Vec<ImageInfo> = images
        .into_iter()
        .map(|img| {
            let id = img.id.clone();
            ImageInfo {
                id: id.clone(),
                short_id: id.chars().skip(7).take(12).collect(), // sha256: 제거 후 12자
                repo_tags: img.repo_tags.unwrap_or_default(),
                repo_digests: img.repo_digests.unwrap_or_default(),
                created: chrono::DateTime::from_timestamp(img.created, 0)
                    .map(|dt| dt.to_rfc3339())
                    .unwrap_or_default(),
                size: img.size as u64,
                virtual_size: img.virtual_size.unwrap_or(0) as u64,
                labels: img.labels.unwrap_or_default(),
                containers: img.containers.unwrap_or(0) as i32,
            }
        })
        .collect();

    Ok(result)
}

pub async fn remove_image_impl(
    docker: &DockerClient,
    image_id: &str,
    force: bool
) -> Result<bool, String> {
    let client = docker.get_client().await?;

    let options = RemoveImageOptions {
        force,
        noprune: false,
    };

    client.remove_image(image_id, Some(options), None).await
        .map_err(|e| format!("Failed to remove image: {}", e))?;

    Ok(true)
}
```

---

## 시스템 정보

```rust
// src-tauri/src/docker/system.rs

use super::client::DockerClient;
use super::models::{DockerStatus, DockerSystemInfo};

pub async fn get_docker_status_impl(docker: &DockerClient) -> DockerStatus {
    match docker.get_client().await {
        Ok(client) => {
            match client.version().await {
                Ok(version) => {
                    DockerStatus {
                        connected: true,
                        version: version.version,
                        api_version: version.api_version,
                        os: version.os,
                        arch: version.arch,
                        error: None,
                    }
                }
                Err(e) => {
                    DockerStatus {
                        connected: false,
                        version: None,
                        api_version: None,
                        os: None,
                        arch: None,
                        error: Some(e.to_string()),
                    }
                }
            }
        }
        Err(e) => {
            DockerStatus {
                connected: false,
                version: None,
                api_version: None,
                os: None,
                arch: None,
                error: Some(e),
            }
        }
    }
}

pub async fn get_system_info_impl(docker: &DockerClient) -> Result<DockerSystemInfo, String> {
    let client = docker.get_client().await?;

    let info = client.info().await
        .map_err(|e| format!("Failed to get system info: {}", e))?;

    Ok(DockerSystemInfo {
        containers: info.containers.unwrap_or(0) as i32,
        containers_running: info.containers_running.unwrap_or(0) as i32,
        containers_paused: info.containers_paused.unwrap_or(0) as i32,
        containers_stopped: info.containers_stopped.unwrap_or(0) as i32,
        images: info.images.unwrap_or(0) as i32,
        memory_total: info.mem_total.unwrap_or(0) as u64,
        cpus: info.ncpu.unwrap_or(0) as i32,
        server_version: info.server_version.unwrap_or_default(),
        operating_system: info.operating_system.unwrap_or_default(),
        architecture: info.architecture.unwrap_or_default(),
    })
}
```

---

## Tauri Commands

```rust
// src-tauri/src/docker/commands.rs

use super::client::DockerClient;
use super::containers::*;
use super::images::*;
use super::logs::*;
use super::system::*;
use super::models::*;
use tauri::State;

#[tauri::command]
pub async fn get_docker_status(
    docker: State<'_, DockerClient>
) -> Result<DockerStatus, String> {
    Ok(get_docker_status_impl(&docker).await)
}

#[tauri::command]
pub async fn connect_docker(
    docker: State<'_, DockerClient>
) -> Result<bool, String> {
    docker.connect().await?;
    Ok(true)
}

#[tauri::command]
pub async fn get_system_info(
    docker: State<'_, DockerClient>
) -> Result<DockerSystemInfo, String> {
    get_system_info_impl(&docker).await
}

#[tauri::command]
pub async fn list_containers(
    docker: State<'_, DockerClient>,
    all: bool
) -> Result<Vec<ContainerInfo>, String> {
    list_containers_impl(&docker, all).await
}

#[tauri::command]
pub async fn inspect_container(
    docker: State<'_, DockerClient>,
    container_id: String
) -> Result<ContainerDetail, String> {
    inspect_container_impl(&docker, &container_id).await
}

#[tauri::command]
pub async fn container_action(
    docker: State<'_, DockerClient>,
    container_id: String,
    action: String
) -> Result<bool, String> {
    container_action_impl(&docker, &container_id, &action).await
}

#[tauri::command]
pub async fn get_container_logs(
    docker: State<'_, DockerClient>,
    container_id: String,
    tail: Option<u32>
) -> Result<Vec<LogEntry>, String> {
    get_container_logs_impl(&docker, &container_id, tail).await
}

#[tauri::command]
pub async fn list_images(
    docker: State<'_, DockerClient>
) -> Result<Vec<ImageInfo>, String> {
    list_images_impl(&docker).await
}

#[tauri::command]
pub async fn remove_image(
    docker: State<'_, DockerClient>,
    image_id: String,
    force: bool
) -> Result<bool, String> {
    remove_image_impl(&docker, &image_id, force).await
}

// 로그 스트리밍 시작
#[tauri::command]
pub async fn start_log_stream(
    docker: State<'_, DockerClient>,
    container_id: String,
    app_handle: tauri::AppHandle
) -> Result<(), String> {
    // 백그라운드 태스크로 실행
    let docker_clone = docker.inner().clone();
    let container_id_clone = container_id.clone();

    tauri::async_runtime::spawn(async move {
        let _ = stream_container_logs(&docker_clone, &container_id_clone, app_handle).await;
    });

    Ok(())
}
```

---

## UI 컴포넌트

### 메인 대시보드 레이아웃

```
┌─────────────────────────────────────────────────────────┐
│  Docker Dashboard                        🟢 Connected   │
│  Version: 24.0.7  │  Containers: 5  │  Images: 12      │
├─────────────────────────────────────────────────────────┤
│  [Containers] [Images] [Volumes] [Networks]             │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  🔍 [Search containers...]              [Show All ✓]    │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐│
│  │ Status│ Name          │ Image      │ Ports │Actions││
│  ├───────┼───────────────┼────────────┼───────┼───────┤│
│  │ 🟢    │ nginx-proxy   │ nginx:1.21 │ 80→80 │ ⏹️🔄🗑️││
│  │ 🟢    │ postgres-db   │ postgres:15│ 5432  │ ⏹️🔄🗑️││
│  │ 🔴    │ redis-cache   │ redis:7    │       │ ▶️  🗑️││
│  │ 🟢    │ app-backend   │ myapp:dev  │ 3000  │ ⏹️🔄🗑️││
│  └─────────────────────────────────────────────────────┘│
│                                                          │
│  Selected: nginx-proxy                                   │
│  ┌─────────────────────────────────────────────────────┐│
│  │ [Info] [Logs] [Env] [Mounts]                        ││
│  │                                                      ││
│  │ 2024-01-15 10:30:00 [stdout] nginx started          ││
│  │ 2024-01-15 10:30:01 [stdout] listening on port 80   ││
│  │ 2024-01-15 10:31:15 [stdout] GET / 200              ││
│  │ ...                                                  ││
│  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

### 이미지 탭

```
┌─────────────────────────────────────────────────────────┐
│  [Containers] [Images ✓] [Volumes] [Networks]           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  🔍 [Search images...]                                   │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐│
│  │ Repository:Tag      │ ID      │ Size    │ Actions  ││
│  ├─────────────────────┼─────────┼─────────┼──────────┤│
│  │ nginx:1.21          │ abc123  │ 142 MB  │ 🗑️       ││
│  │ nginx:latest        │ abc123  │ 142 MB  │ 🗑️       ││
│  │ postgres:15         │ def456  │ 379 MB  │ 🗑️       ││
│  │ redis:7             │ ghi789  │ 117 MB  │ 🗑️       ││
│  │ <none>:<none>       │ xyz000  │ 85 MB   │ 🗑️       ││
│  └─────────────────────────────────────────────────────┘│
│                                                          │
│  Total: 12 images, 2.4 GB                               │
│                                                          │
│  [Prune Unused Images]                                   │
└─────────────────────────────────────────────────────────┘
```

### React 컴포넌트 구조

```
src/features/docker/
├── DockerPage.tsx            # 메인 페이지
├── components/
│   ├── ConnectionStatus.tsx  # 연결 상태 표시
│   ├── SystemStats.tsx       # 시스템 통계
│   ├── ContainerList.tsx     # 컨테이너 목록
│   ├── ContainerRow.tsx      # 컨테이너 행
│   ├── ContainerDetail.tsx   # 컨테이너 상세
│   ├── ContainerLogs.tsx     # 로그 뷰어
│   ├── ImageList.tsx         # 이미지 목록
│   ├── ImageRow.tsx          # 이미지 행
│   └── TabNavigation.tsx     # 탭 네비게이션
├── hooks/
│   ├── useDocker.ts          # Docker 상태 관리
│   ├── useContainers.ts      # 컨테이너 관리
│   ├── useImages.ts          # 이미지 관리
│   └── useContainerLogs.ts   # 로그 스트리밍
└── types/
    └── index.ts              # 타입 정의
```

### useDocker 훅

```typescript
// src/features/docker/hooks/useDocker.ts

import { useState, useEffect, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import type { DockerStatus, DockerSystemInfo } from '../types';

interface UseDockerReturn {
  status: DockerStatus | null;
  systemInfo: DockerSystemInfo | null;
  loading: boolean;
  error: string | null;

  connect: () => Promise<void>;
  refresh: () => Promise<void>;
}

export function useDocker(): UseDockerReturn {
  const [status, setStatus] = useState<DockerStatus | null>(null);
  const [systemInfo, setSystemInfo] = useState<DockerSystemInfo | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchStatus = useCallback(async () => {
    try {
      const dockerStatus = await invoke<DockerStatus>('get_docker_status');
      setStatus(dockerStatus);

      if (dockerStatus.connected) {
        const info = await invoke<DockerSystemInfo>('get_system_info');
        setSystemInfo(info);
      }
    } catch (err) {
      setError(err as string);
    }
  }, []);

  const connect = useCallback(async () => {
    setLoading(true);
    setError(null);

    try {
      await invoke('connect_docker');
      await fetchStatus();
    } catch (err) {
      setError(err as string);
    } finally {
      setLoading(false);
    }
  }, [fetchStatus]);

  const refresh = useCallback(async () => {
    setLoading(true);
    await fetchStatus();
    setLoading(false);
  }, [fetchStatus]);

  useEffect(() => {
    connect();

    // 30초마다 상태 갱신
    const interval = setInterval(fetchStatus, 30000);

    return () => clearInterval(interval);
  }, [connect, fetchStatus]);

  return {
    status,
    systemInfo,
    loading,
    error,
    connect,
    refresh,
  };
}
```

### useContainers 훅

```typescript
// src/features/docker/hooks/useContainers.ts

import { useState, useEffect, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import type { ContainerInfo, ContainerDetail, ContainerAction } from '../types';

interface UseContainersReturn {
  containers: ContainerInfo[];
  selectedContainer: ContainerDetail | null;
  loading: boolean;
  error: string | null;
  showAll: boolean;

  setShowAll: (show: boolean) => void;
  selectContainer: (id: string) => Promise<void>;
  performAction: (id: string, action: ContainerAction) => Promise<void>;
  refresh: () => Promise<void>;
}

export function useContainers(): UseContainersReturn {
  const [containers, setContainers] = useState<ContainerInfo[]>([]);
  const [selectedContainer, setSelectedContainer] = useState<ContainerDetail | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [showAll, setShowAll] = useState(true);

  const fetchContainers = useCallback(async () => {
    try {
      const data = await invoke<ContainerInfo[]>('list_containers', { all: showAll });
      setContainers(data);
    } catch (err) {
      setError(err as string);
    }
  }, [showAll]);

  const selectContainer = useCallback(async (id: string) => {
    try {
      const detail = await invoke<ContainerDetail>('inspect_container', { containerId: id });
      setSelectedContainer(detail);
    } catch (err) {
      setError(err as string);
    }
  }, []);

  const performAction = useCallback(async (id: string, action: ContainerAction) => {
    try {
      await invoke('container_action', { containerId: id, action });
      await fetchContainers();

      // 선택된 컨테이너가 삭제되면 선택 해제
      if (action === 'remove' && selectedContainer?.info.id === id) {
        setSelectedContainer(null);
      }
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, [fetchContainers, selectedContainer]);

  const refresh = useCallback(async () => {
    setLoading(true);
    await fetchContainers();
    setLoading(false);
  }, [fetchContainers]);

  useEffect(() => {
    refresh();

    // 5초마다 목록 갱신
    const interval = setInterval(fetchContainers, 5000);

    return () => clearInterval(interval);
  }, [refresh, fetchContainers]);

  return {
    containers,
    selectedContainer,
    loading,
    error,
    showAll,
    setShowAll,
    selectContainer,
    performAction,
    refresh,
  };
}
```

### useContainerLogs 훅

```typescript
// src/features/docker/hooks/useContainerLogs.ts

import { useState, useEffect, useCallback, useRef } from 'react';
import { invoke } from '@tauri-apps/api/core';
import { listen } from '@tauri-apps/api/event';
import type { LogEntry } from '../types';

interface UseContainerLogsReturn {
  logs: LogEntry[];
  streaming: boolean;
  error: string | null;

  startStreaming: () => void;
  stopStreaming: () => void;
  clear: () => void;
}

const MAX_LOGS = 10000;

export function useContainerLogs(containerId: string | null): UseContainerLogsReturn {
  const [logs, setLogs] = useState<LogEntry[]>([]);
  const [streaming, setStreaming] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const unlistenRef = useRef<(() => void) | null>(null);

  // 초기 로그 로드
  useEffect(() => {
    if (!containerId) {
      setLogs([]);
      return;
    }

    const loadInitialLogs = async () => {
      try {
        const initialLogs = await invoke<LogEntry[]>('get_container_logs', {
          containerId,
          tail: 100,
        });
        setLogs(initialLogs);
      } catch (err) {
        setError(err as string);
      }
    };

    loadInitialLogs();
  }, [containerId]);

  const startStreaming = useCallback(async () => {
    if (!containerId || streaming) return;

    try {
      // 이벤트 리스너 설정
      const unlisten = await listen<LogEntry>('container-log', (event) => {
        setLogs(prev => {
          const newLogs = [...prev, event.payload];
          // 최대 로그 수 제한
          if (newLogs.length > MAX_LOGS) {
            return newLogs.slice(-MAX_LOGS);
          }
          return newLogs;
        });
      });

      unlistenRef.current = unlisten;

      // 스트리밍 시작
      await invoke('start_log_stream', { containerId });
      setStreaming(true);
    } catch (err) {
      setError(err as string);
    }
  }, [containerId, streaming]);

  const stopStreaming = useCallback(() => {
    if (unlistenRef.current) {
      unlistenRef.current();
      unlistenRef.current = null;
    }
    setStreaming(false);
  }, []);

  const clear = useCallback(() => {
    setLogs([]);
  }, []);

  // 컴포넌트 언마운트 시 정리
  useEffect(() => {
    return () => {
      if (unlistenRef.current) {
        unlistenRef.current();
      }
    };
  }, []);

  return {
    logs,
    streaming,
    error,
    startStreaming,
    stopStreaming,
    clear,
  };
}
```

---

## 테스트 케이스

### Rust 유닛 테스트

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Docker 클라이언트 모킹이 필요
    // bollard의 mock 기능 또는 mockall 사용

    #[tokio::test]
    async fn test_convert_container_summary() {
        use bollard::models::ContainerSummary;

        let summary = ContainerSummary {
            id: Some("abc123def456".to_string()),
            names: Some(vec!["/my-container".to_string()]),
            image: Some("nginx:latest".to_string()),
            state: Some("running".to_string()),
            status: Some("Up 2 hours".to_string()),
            ..Default::default()
        };

        let info = convert_container_summary(summary);

        assert_eq!(info.short_id, "abc123def456");
        assert_eq!(info.name, "my-container");
        assert_eq!(info.image, "nginx:latest");
        assert_eq!(info.state, "running");
    }

    #[test]
    fn test_log_entry_parsing() {
        let raw = "2024-01-15T10:30:00.123456789Z Hello World";

        let space_pos = raw.find(' ').unwrap();
        let timestamp = &raw[..space_pos];
        let message = &raw[space_pos + 1..];

        assert_eq!(timestamp, "2024-01-15T10:30:00.123456789Z");
        assert_eq!(message, "Hello World");
    }
}
```

### Frontend 테스트

```typescript
// src/features/docker/__tests__/useContainers.test.ts

import { renderHook, act, waitFor } from '@testing-library/react';
import { vi } from 'vitest';
import { useContainers } from '../hooks/useContainers';

// Tauri invoke 모킹
vi.mock('@tauri-apps/api/core', () => ({
  invoke: vi.fn(),
}));

import { invoke } from '@tauri-apps/api/core';

describe('useContainers', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('should load containers on mount', async () => {
    const mockContainers = [
      { id: '123', name: 'test-container', state: 'running' },
    ];

    (invoke as any).mockResolvedValue(mockContainers);

    const { result } = renderHook(() => useContainers());

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.containers).toEqual(mockContainers);
  });

  it('should perform container action', async () => {
    (invoke as any).mockResolvedValue(true);

    const { result } = renderHook(() => useContainers());

    await act(async () => {
      await result.current.performAction('123', 'stop');
    });

    expect(invoke).toHaveBeenCalledWith('container_action', {
      containerId: '123',
      action: 'stop',
    });
  });
});
```

---

## 에러 처리

### Docker 연결 실패

```typescript
// src/features/docker/components/ConnectionStatus.tsx

import { useDocker } from '../hooks/useDocker';

export function ConnectionStatus() {
  const { status, loading, connect } = useDocker();

  if (loading) {
    return <div className="badge badge-ghost">Connecting...</div>;
  }

  if (!status?.connected) {
    return (
      <div className="alert alert-error">
        <span>Docker is not connected</span>
        <div className="flex gap-2">
          <button className="btn btn-sm" onClick={connect}>
            Retry
          </button>
          <a
            href="https://docs.docker.com/get-docker/"
            target="_blank"
            rel="noopener noreferrer"
            className="btn btn-sm btn-ghost"
          >
            Install Docker
          </a>
        </div>
        {status?.error && (
          <div className="text-sm opacity-70">{status.error}</div>
        )}
      </div>
    );
  }

  return (
    <div className="badge badge-success gap-1">
      <span className="w-2 h-2 bg-success rounded-full animate-pulse" />
      Connected - v{status.version}
    </div>
  );
}
```

---

## 보안 고려사항

1. **Docker Socket 접근**: 호스트의 Docker socket에 대한 접근 권한 필요
2. **컨테이너 삭제 확인**: force 삭제 전 확인 다이얼로그
3. **민감 환경변수**: 컨테이너 환경변수 중 민감 정보 마스킹
4. **권한 없는 작업**: 권한 오류 시 명확한 안내 메시지

---

## Cargo.toml 추가 의존성

```toml
[dependencies]
# Docker API
bollard = "0.16"
futures-util = "0.3"  # 스트리밍용
```

---

## 참고 자료

- [Docker Engine API](https://docs.docker.com/engine/api/)
- [bollard crate documentation](https://docs.rs/bollard/)
- [Docker Desktop alternatives](https://www.docker.com/products/docker-desktop/alternatives/)
