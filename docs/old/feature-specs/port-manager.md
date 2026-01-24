# Port Manager 상세 스펙

> 시스템 포트 모니터링 및 프로세스 관리

## 개요

### 목적
개발 중 자주 필요한 "어떤 프로세스가 이 포트를 사용하고 있는가?" 확인 및 프로세스 종료

### 주요 기능
1. 사용 중인 포트 목록 조회
2. 포트별 프로세스 정보 표시
3. 포트 필터링/검색
4. 프로세스 종료

---

## 요구사항

### 기능 요구사항

| ID | 기능 | 우선순위 | MVP |
|----|------|---------|-----|
| PM-001 | 포트 목록 조회 | 필수 | O |
| PM-002 | PID, 프로세스명 표시 | 필수 | O |
| PM-003 | 새로고침 버튼 | 필수 | O |
| PM-004 | 포트 번호 필터링 | 높음 | O |
| PM-005 | 프로세스명 검색 | 높음 | O |
| PM-006 | 프로세스 종료 | 높음 | △ |
| PM-007 | 자동 새로고침 | 중간 | X |
| PM-008 | 프로세스 상세 정보 | 낮음 | X |

### 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| 응답 시간 | 포트 조회 < 2초 |
| 플랫폼 | Windows, Linux, macOS |
| 권한 | 일반 사용자 권한 |

---

## 데이터 모델

### TypeScript (Frontend)

```typescript
// src/types/port.ts

export interface PortInfo {
  id: string;              // 고유 식별자 (port:pid)
  port: number;            // 포트 번호
  pid: number;             // 프로세스 ID
  processName: string;     // 프로세스 이름
  protocol: 'TCP' | 'UDP'; // 프로토콜
  localAddress: string;    // 로컬 주소 (0.0.0.0, 127.0.0.1 등)
  state: PortState;        // 연결 상태
}

export type PortState =
  | 'LISTENING'
  | 'ESTABLISHED'
  | 'TIME_WAIT'
  | 'CLOSE_WAIT'
  | 'CLOSED';

export interface ProcessInfo {
  pid: number;
  name: string;
  path: string | null;
  memoryUsage: number;    // bytes
  cpuUsage: number;       // percentage
  startTime: string;      // ISO 8601
}

export interface PortFilter {
  portRange?: { min: number; max: number };
  processName?: string;
  states?: PortState[];
  protocols?: ('TCP' | 'UDP')[];
}
```

### Rust (Backend)

```rust
// src-tauri/src/models/port.rs

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PortInfo {
    pub id: String,
    pub port: u16,
    pub pid: u32,
    pub process_name: String,
    pub protocol: String,
    pub local_address: String,
    pub state: String,
}

impl PortInfo {
    pub fn new(port: u16, pid: u32, process_name: String, protocol: &str, local_address: &str, state: &str) -> Self {
        Self {
            id: format!("{}:{}", port, pid),
            port,
            pid,
            process_name,
            protocol: protocol.to_string(),
            local_address: local_address.to_string(),
            state: state.to_string(),
        }
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ProcessInfo {
    pub pid: u32,
    pub name: String,
    pub path: Option<String>,
    pub memory_usage: u64,
    pub cpu_usage: f32,
    pub start_time: String,
}

#[derive(Debug, Deserialize)]
pub struct PortFilter {
    pub port_min: Option<u16>,
    pub port_max: Option<u16>,
    pub process_name: Option<String>,
    pub states: Option<Vec<String>>,
    pub protocols: Option<Vec<String>>,
}
```

---

## API 설계

### Commands

#### get_ports

```rust
#[tauri::command]
pub async fn get_ports(filter: Option<PortFilter>) -> Result<Vec<PortInfo>, AppError> {
    let mut ports = port_service::get_all_ports()?;

    if let Some(f) = filter {
        ports = port_service::filter_ports(ports, f);
    }

    Ok(ports)
}
```

#### kill_process

```rust
#[tauri::command]
pub async fn kill_process(pid: u32) -> Result<bool, AppError> {
    port_service::kill_process(pid)
}
```

#### get_process_info

```rust
#[tauri::command]
pub async fn get_process_info(pid: u32) -> Result<ProcessInfo, AppError> {
    port_service::get_process_info(pid)
}
```

---

## 플랫폼별 구현

### Windows

**명령어:**
```
netstat -ano
```

**출력 예시:**
```
Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       1120
  TCP    0.0.0.0:3000           0.0.0.0:0              LISTENING       15432
  TCP    127.0.0.1:5432         0.0.0.0:0              LISTENING       8976
```

**파싱 구현:**
```rust
#[cfg(target_os = "windows")]
pub fn get_ports_windows() -> Result<Vec<PortInfo>, AppError> {
    use std::process::Command;

    let output = Command::new("netstat")
        .args(["-ano"])
        .output()
        .map_err(|e| AppError::CommandFailed(e.to_string()))?;

    let stdout = String::from_utf8_lossy(&output.stdout);
    let mut ports = Vec::new();

    for line in stdout.lines().skip(4) {  // 헤더 스킵
        if let Some(port_info) = parse_netstat_line(line) {
            ports.push(port_info);
        }
    }

    // 프로세스 이름 조회
    for port in &mut ports {
        if let Ok(name) = get_process_name_windows(port.pid) {
            port.process_name = name;
        }
    }

    Ok(ports)
}

fn parse_netstat_line(line: &str) -> Option<PortInfo> {
    let parts: Vec<&str> = line.split_whitespace().collect();

    if parts.len() < 5 {
        return None;
    }

    let protocol = parts[0];
    if protocol != "TCP" && protocol != "UDP" {
        return None;
    }

    let local_addr = parts[1];
    let state = if protocol == "TCP" { parts[3] } else { "STATELESS" };
    let pid_idx = if protocol == "TCP" { 4 } else { 3 };
    let pid: u32 = parts.get(pid_idx)?.parse().ok()?;

    // 포트 번호 추출
    let port: u16 = local_addr
        .rsplit(':')
        .next()?
        .parse()
        .ok()?;

    Some(PortInfo::new(port, pid, String::new(), protocol, local_addr, state))
}

fn get_process_name_windows(pid: u32) -> Result<String, AppError> {
    let output = Command::new("tasklist")
        .args(["/FI", &format!("PID eq {}", pid), "/FO", "CSV", "/NH"])
        .output()
        .map_err(|e| AppError::CommandFailed(e.to_string()))?;

    let stdout = String::from_utf8_lossy(&output.stdout);
    // "process.exe","1234","Console","1","10,000 K"
    let name = stdout
        .split(',')
        .next()
        .map(|s| s.trim_matches('"').to_string())
        .unwrap_or_default();

    Ok(name)
}
```

### Linux

**명령어:**
```
ss -tulpn
```

**출력 예시:**
```
Netid  State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
tcp    LISTEN  0       128      0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=1234,fd=3))
tcp    LISTEN  0       511      0.0.0.0:3000         0.0.0.0:*          users:(("node",pid=5678,fd=19))
```

**파싱 구현:**
```rust
#[cfg(target_os = "linux")]
pub fn get_ports_linux() -> Result<Vec<PortInfo>, AppError> {
    use std::process::Command;

    let output = Command::new("ss")
        .args(["-tulpn"])
        .output()
        .map_err(|e| AppError::CommandFailed(e.to_string()))?;

    let stdout = String::from_utf8_lossy(&output.stdout);
    let mut ports = Vec::new();

    for line in stdout.lines().skip(1) {  // 헤더 스킵
        if let Some(port_info) = parse_ss_line(line) {
            ports.push(port_info);
        }
    }

    Ok(ports)
}

fn parse_ss_line(line: &str) -> Option<PortInfo> {
    let parts: Vec<&str> = line.split_whitespace().collect();

    if parts.len() < 6 {
        return None;
    }

    let protocol = match parts[0] {
        "tcp" => "TCP",
        "udp" => "UDP",
        _ => return None,
    };

    let state = parts[1];
    let local_addr = parts[4];

    // 포트 추출 (0.0.0.0:3000 또는 [::]:3000)
    let port: u16 = local_addr
        .rsplit(':')
        .next()?
        .parse()
        .ok()?;

    // PID와 프로세스명 추출
    // users:(("node",pid=5678,fd=19))
    let process_info = parts.get(6).unwrap_or(&"");
    let (pid, name) = parse_ss_process_info(process_info);

    Some(PortInfo::new(port, pid, name, protocol, local_addr, state))
}

fn parse_ss_process_info(info: &str) -> (u32, String) {
    use regex::Regex;

    let re = Regex::new(r#"\("([^"]+)",pid=(\d+)"#).ok();

    if let Some(re) = re {
        if let Some(caps) = re.captures(info) {
            let name = caps.get(1).map(|m| m.as_str().to_string()).unwrap_or_default();
            let pid = caps.get(2).and_then(|m| m.as_str().parse().ok()).unwrap_or(0);
            return (pid, name);
        }
    }

    (0, String::new())
}
```

### macOS

**명령어:**
```
lsof -iTCP -sTCP:LISTEN -P -n
```

**출력 예시:**
```
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node     1234 user   19u  IPv4 0x1234      0t0  TCP *:3000 (LISTEN)
postgres 5678 user    5u  IPv4 0x5678      0t0  TCP 127.0.0.1:5432 (LISTEN)
```

**파싱 구현:**
```rust
#[cfg(target_os = "macos")]
pub fn get_ports_macos() -> Result<Vec<PortInfo>, AppError> {
    use std::process::Command;

    let output = Command::new("lsof")
        .args(["-iTCP", "-sTCP:LISTEN", "-P", "-n"])
        .output()
        .map_err(|e| AppError::CommandFailed(e.to_string()))?;

    let stdout = String::from_utf8_lossy(&output.stdout);
    let mut ports = Vec::new();

    for line in stdout.lines().skip(1) {  // 헤더 스킵
        if let Some(port_info) = parse_lsof_line(line) {
            ports.push(port_info);
        }
    }

    Ok(ports)
}

fn parse_lsof_line(line: &str) -> Option<PortInfo> {
    let parts: Vec<&str> = line.split_whitespace().collect();

    if parts.len() < 9 {
        return None;
    }

    let process_name = parts[0].to_string();
    let pid: u32 = parts[1].parse().ok()?;
    let name = parts[8];  // *:3000 또는 127.0.0.1:5432

    // 포트 추출
    let port: u16 = name
        .rsplit(':')
        .next()?
        .parse()
        .ok()?;

    let local_address = name.replace(&format!(":{}", port), "");

    Some(PortInfo::new(port, pid, process_name, "TCP", &local_address, "LISTENING"))
}
```

### 프로세스 종료

```rust
pub fn kill_process(pid: u32) -> Result<bool, AppError> {
    use std::process::Command;

    #[cfg(target_os = "windows")]
    let result = Command::new("taskkill")
        .args(["/PID", &pid.to_string(), "/F"])
        .status();

    #[cfg(not(target_os = "windows"))]
    let result = Command::new("kill")
        .args(["-9", &pid.to_string()])
        .status();

    match result {
        Ok(status) => Ok(status.success()),
        Err(e) => Err(AppError::CommandFailed(e.to_string())),
    }
}
```

---

## UI 설계

### 와이어프레임

```
┌──────────────────────────────────────────────────────────────┐
│  Port Manager                                                 │
│                                                               │
│  ┌─────────────────────────────────┐  ┌──────────┐  ┌──────┐│
│  │ 🔍 Search processes...          │  │ Protocol │  │ 🔄   ││
│  └─────────────────────────────────┘  └──────────┘  └──────┘│
│                                                               │
│  ┌──────────────────────────────────────────────────────────┐│
│  │ Port   │ PID    │ Process      │ Protocol │ State │     ││
│  ├──────────────────────────────────────────────────────────┤│
│  │ 3000   │ 15432  │ node         │ TCP      │ 🟢    │ [X] ││
│  │ 5432   │ 8976   │ postgres     │ TCP      │ 🟢    │ [X] ││
│  │ 6379   │ 9012   │ redis-server │ TCP      │ 🟢    │ [X] ││
│  │ 8080   │ 12345  │ java         │ TCP      │ 🟢    │ [X] ││
│  └──────────────────────────────────────────────────────────┘│
│                                                               │
│  Total: 4 ports in use                                        │
└──────────────────────────────────────────────────────────────┘
```

### 컴포넌트 구조

```
PortManager/
├── index.tsx           # 메인 페이지
├── components/
│   ├── PortTable.tsx   # 포트 테이블
│   ├── PortRow.tsx     # 테이블 행
│   ├── PortFilter.tsx  # 필터 UI
│   └── KillDialog.tsx  # 종료 확인 다이얼로그
└── hooks/
    └── usePorts.ts     # 데이터 fetching hook
```

### 컴포넌트 구현

**usePorts Hook:**
```typescript
// src/pages/PortManager/hooks/usePorts.ts
import { useState, useEffect, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import type { PortInfo, PortFilter } from '../../../types/port';

export function usePorts() {
  const [ports, setPorts] = useState<PortInfo[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchPorts = useCallback(async (filter?: PortFilter) => {
    setLoading(true);
    setError(null);

    try {
      const result = await invoke<PortInfo[]>('get_ports', { filter });
      setPorts(result);
    } catch (err) {
      setError((err as Error).message);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchPorts();
  }, [fetchPorts]);

  const killProcess = useCallback(async (pid: number) => {
    try {
      await invoke('kill_process', { pid });
      await fetchPorts();  // 새로고침
      return true;
    } catch (err) {
      setError((err as Error).message);
      return false;
    }
  }, [fetchPorts]);

  return {
    ports,
    loading,
    error,
    refresh: fetchPorts,
    killProcess,
  };
}
```

**PortManager 페이지:**
```typescript
// src/pages/PortManager/index.tsx
import { useState } from 'react';
import { RefreshCw, Search } from 'lucide-react';
import { usePorts } from './hooks/usePorts';
import { PortTable } from './components/PortTable';
import { Button } from '../../components/common/Button';

export function PortManager() {
  const { ports, loading, error, refresh, killProcess } = usePorts();
  const [search, setSearch] = useState('');

  const filteredPorts = ports.filter(
    (port) =>
      port.processName.toLowerCase().includes(search.toLowerCase()) ||
      port.port.toString().includes(search)
  );

  return (
    <div className="space-y-4">
      {/* Header */}
      <div className="flex items-center justify-between">
        <h1 className="text-xl font-bold">Port Manager</h1>
        <Button onClick={() => refresh()} disabled={loading}>
          <RefreshCw className={`w-4 h-4 mr-2 ${loading ? 'animate-spin' : ''}`} />
          Refresh
        </Button>
      </div>

      {/* Search */}
      <div className="relative">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-text-muted" />
        <input
          type="text"
          placeholder="Search by port or process name..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
          className="w-full pl-10 pr-4 py-2 bg-bg-secondary border border-border rounded-lg
                     text-sm focus:outline-none focus:ring-2 focus:ring-accent"
        />
      </div>

      {/* Error */}
      {error && (
        <div className="bg-error/10 text-error px-4 py-3 rounded-lg">
          {error}
        </div>
      )}

      {/* Table */}
      <PortTable
        ports={filteredPorts}
        loading={loading}
        onKill={killProcess}
      />

      {/* Footer */}
      <div className="text-sm text-text-secondary">
        Total: {filteredPorts.length} ports in use
      </div>
    </div>
  );
}
```

---

## 에러 처리

| 에러 상황 | 처리 방법 |
|----------|----------|
| 명령 실행 실패 | 에러 메시지 표시, 재시도 버튼 |
| 파싱 실패 | 해당 라인 스킵, 로그 기록 |
| 권한 부족 (kill) | 권한 필요 안내 메시지 |
| 프로세스 없음 | "Process not found" 메시지 |

---

## 테스트 케이스

### 유닛 테스트

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_netstat_line_tcp() {
        let line = "  TCP    0.0.0.0:3000           0.0.0.0:0              LISTENING       1234";
        let result = parse_netstat_line(line);

        assert!(result.is_some());
        let port = result.unwrap();
        assert_eq!(port.port, 3000);
        assert_eq!(port.pid, 1234);
        assert_eq!(port.protocol, "TCP");
        assert_eq!(port.state, "LISTENING");
    }

    #[test]
    fn test_parse_netstat_line_udp() {
        let line = "  UDP    0.0.0.0:53             *:*                                    4567";
        let result = parse_netstat_line(line);

        assert!(result.is_some());
        let port = result.unwrap();
        assert_eq!(port.port, 53);
        assert_eq!(port.pid, 4567);
        assert_eq!(port.protocol, "UDP");
    }

    #[test]
    fn test_parse_netstat_line_invalid() {
        let line = "Invalid line";
        let result = parse_netstat_line(line);
        assert!(result.is_none());
    }
}
```

---

## 향후 개선사항

1. **자동 새로고침**: 주기적 폴링 또는 시스템 이벤트 감지
2. **프로세스 상세 정보**: CPU, 메모리 사용량 표시
3. **포트 예약**: 특정 포트 모니터링 알림
4. **히스토리**: 포트 사용 이력 저장
