# Hosts Manager 기능 명세서

> 시스템 hosts 파일 편집 및 프로필 관리

## 개요

Hosts Manager는 시스템의 hosts 파일을 GUI로 편리하게 편집하고, 환경별 프로필을 저장/적용할 수 있는 기능입니다.

**hosts 파일 위치:**
- Windows: `C:\Windows\System32\drivers\etc\hosts`
- Linux: `/etc/hosts`
- macOS: `/etc/hosts`

---

## 요구사항

### 기능 요구사항

| ID | 기능 | 설명 | MVP |
|----|------|------|-----|
| H-01 | 엔트리 목록 조회 | hosts 파일의 모든 엔트리를 테이블로 표시 | ✅ |
| H-02 | 엔트리 추가 | 새로운 IP-호스트명 매핑 추가 | ✅ |
| H-03 | 엔트리 수정 | 기존 엔트리의 IP, 호스트명, 주석 수정 | ✅ |
| H-04 | 엔트리 삭제 | 선택한 엔트리 삭제 | ✅ |
| H-05 | 엔트리 토글 | 주석 처리로 활성화/비활성화 | ✅ |
| H-06 | 검색/필터 | IP, 호스트명으로 필터링 | ✅ |
| H-07 | 프로필 저장 | 현재 설정을 프로필로 저장 | ⬜ |
| H-08 | 프로필 적용 | 저장된 프로필을 hosts에 적용 | ⬜ |
| H-09 | 프로필 내보내기 | 프로필을 파일로 내보내기 | ⬜ |
| H-10 | 백업/복원 | hosts 파일 백업 및 복원 | ⬜ |
| H-11 | DNS 캐시 플러시 | 변경 후 DNS 캐시 초기화 | ⬜ |
| H-12 | 중복 검사 | 동일 호스트명 중복 경고 | ✅ |
| H-13 | 문법 검증 | IP 주소 및 호스트명 유효성 검사 | ✅ |

### 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| 권한 | 파일 저장 시 관리자 권한 필요 |
| 백업 | 저장 전 자동 백업 생성 |
| 원자성 | 저장 실패 시 원본 유지 |
| 인코딩 | UTF-8 지원 (주석에 한글 가능) |

---

## 데이터 모델

### TypeScript 인터페이스

```typescript
// src/types/hosts.ts

// 단일 hosts 엔트리
export interface HostEntry {
  id: string;              // UUID
  ip: string;              // IP 주소 (IPv4 또는 IPv6)
  hostname: string;        // 호스트명
  aliases: string[];       // 추가 별칭
  comment: string | null;  // 라인 끝 주석
  enabled: boolean;        // 활성화 여부 (주석 처리 = false)
  lineNumber: number;      // 원본 파일 라인 번호
}

// 프로필 (환경별 설정)
export interface HostsProfile {
  id: string;
  name: string;            // "Development", "Staging", "Production"
  description: string | null;
  entries: HostEntry[];
  createdAt: string;       // ISO 8601
  updatedAt: string;
}

// 백업 정보
export interface HostsBackup {
  id: string;
  filename: string;
  createdAt: string;
  size: number;            // bytes
  entryCount: number;
}

// 검증 결과
export interface ValidationResult {
  valid: boolean;
  errors: ValidationError[];
  warnings: ValidationWarning[];
}

export interface ValidationError {
  field: 'ip' | 'hostname' | 'alias';
  message: string;
  value: string;
}

export interface ValidationWarning {
  type: 'duplicate' | 'system_entry';
  message: string;
  lineNumbers: number[];
}
```

### Rust 구조체

```rust
// src-tauri/src/hosts/models.rs

use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct HostEntry {
    pub id: String,
    pub ip: String,
    pub hostname: String,
    pub aliases: Vec<String>,
    pub comment: Option<String>,
    pub enabled: bool,
    pub line_number: usize,
}

impl HostEntry {
    pub fn new(ip: String, hostname: String) -> Self {
        Self {
            id: Uuid::new_v4().to_string(),
            ip,
            hostname,
            aliases: Vec::new(),
            comment: None,
            enabled: true,
            line_number: 0,
        }
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct HostsProfile {
    pub id: String,
    pub name: String,
    pub description: Option<String>,
    pub entries: Vec<HostEntry>,
    pub created_at: String,
    pub updated_at: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct HostsBackup {
    pub id: String,
    pub filename: String,
    pub created_at: String,
    pub size: u64,
    pub entry_count: usize,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ValidationResult {
    pub valid: bool,
    pub errors: Vec<ValidationError>,
    pub warnings: Vec<ValidationWarning>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ValidationError {
    pub field: String,
    pub message: String,
    pub value: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ValidationWarning {
    pub warning_type: String,
    pub message: String,
    pub line_numbers: Vec<usize>,
}
```

---

## hosts 파일 형식

### 표준 형식

```
# 주석 라인
IP주소    호스트명    [별칭...]    # 라인 끝 주석

# 예시
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
192.168.1.100   myserver.local myserver  # 개발 서버

# 비활성화된 엔트리 (주석 처리)
# 10.0.0.50     staging.example.com
```

### 파싱 규칙

1. `#`로 시작하면 주석 또는 비활성화된 엔트리
2. 공백/탭으로 구분
3. 첫 번째 필드: IP 주소
4. 두 번째 필드: 주요 호스트명
5. 나머지 필드: 별칭 (# 이전까지)
6. `#` 이후: 라인 끝 주석

---

## 플랫폼별 구현

### hosts 파일 경로

```rust
// src-tauri/src/hosts/path.rs

pub fn get_hosts_path() -> &'static str {
    #[cfg(target_os = "windows")]
    {
        r"C:\Windows\System32\drivers\etc\hosts"
    }
    #[cfg(target_os = "linux")]
    {
        "/etc/hosts"
    }
    #[cfg(target_os = "macos")]
    {
        "/etc/hosts"
    }
}

pub fn get_backup_dir() -> PathBuf {
    let mut path = dirs::data_local_dir()
        .unwrap_or_else(|| PathBuf::from("."));
    path.push("devtoolkit");
    path.push("hosts_backups");
    path
}
```

### 파일 읽기 (파싱)

```rust
// src-tauri/src/hosts/parser.rs

use super::models::HostEntry;
use regex::Regex;
use uuid::Uuid;

pub fn parse_hosts_file(content: &str) -> Vec<HostEntry> {
    let mut entries = Vec::new();

    for (line_number, line) in content.lines().enumerate() {
        let line_num = line_number + 1; // 1-based
        let trimmed = line.trim();

        // 빈 줄 스킵
        if trimmed.is_empty() {
            continue;
        }

        // 주석 라인 또는 비활성화된 엔트리 확인
        let (is_enabled, content_to_parse) = if trimmed.starts_with('#') {
            // 주석 뒤에 유효한 hosts 엔트리가 있는지 확인
            let after_comment = trimmed[1..].trim();
            if looks_like_entry(after_comment) {
                (false, after_comment)
            } else {
                continue; // 순수 주석 라인
            }
        } else {
            (true, trimmed)
        };

        // 라인 끝 주석 분리
        let (entry_part, comment) = split_inline_comment(content_to_parse);

        // IP와 호스트명 파싱
        if let Some(entry) = parse_entry_line(entry_part, comment, is_enabled, line_num) {
            entries.push(entry);
        }
    }

    entries
}

fn looks_like_entry(s: &str) -> bool {
    // IP 주소로 시작하는지 확인 (간단한 휴리스틱)
    let parts: Vec<&str> = s.split_whitespace().collect();
    if parts.len() < 2 {
        return false;
    }

    // IPv4 또는 IPv6 패턴 확인
    let first = parts[0];
    first.contains('.') || first.contains(':')
}

fn split_inline_comment(s: &str) -> (&str, Option<String>) {
    if let Some(pos) = s.find('#') {
        let entry = s[..pos].trim();
        let comment = s[pos + 1..].trim();
        if comment.is_empty() {
            (entry, None)
        } else {
            (entry, Some(comment.to_string()))
        }
    } else {
        (s, None)
    }
}

fn parse_entry_line(
    entry_part: &str,
    comment: Option<String>,
    enabled: bool,
    line_number: usize
) -> Option<HostEntry> {
    let parts: Vec<&str> = entry_part.split_whitespace().collect();

    if parts.len() < 2 {
        return None;
    }

    let ip = parts[0].to_string();
    let hostname = parts[1].to_string();
    let aliases: Vec<String> = parts[2..]
        .iter()
        .map(|s| s.to_string())
        .collect();

    Some(HostEntry {
        id: Uuid::new_v4().to_string(),
        ip,
        hostname,
        aliases,
        comment,
        enabled,
        line_number,
    })
}
```

### 파일 쓰기 (직렬화)

```rust
// src-tauri/src/hosts/writer.rs

use super::models::HostEntry;

pub fn serialize_hosts_entries(entries: &[HostEntry]) -> String {
    let mut lines = Vec::new();

    // 헤더 주석 추가
    lines.push("# Host entries managed by DevToolkit".to_string());
    lines.push(format!("# Last modified: {}", chrono::Local::now().format("%Y-%m-%d %H:%M:%S")));
    lines.push(String::new());

    for entry in entries {
        let line = format_entry(entry);
        lines.push(line);
    }

    lines.join("\n")
}

fn format_entry(entry: &HostEntry) -> String {
    let mut parts = Vec::new();

    // IP
    parts.push(entry.ip.clone());

    // 호스트명
    parts.push(entry.hostname.clone());

    // 별칭
    for alias in &entry.aliases {
        parts.push(alias.clone());
    }

    let mut line = parts.join("\t");

    // 라인 끝 주석
    if let Some(ref comment) = entry.comment {
        line = format!("{}\t# {}", line, comment);
    }

    // 비활성화면 주석 처리
    if !entry.enabled {
        line = format!("# {}", line);
    }

    line
}
```

### 관리자 권한으로 저장

```rust
// src-tauri/src/hosts/elevated.rs

use std::process::Command;
use std::io::Write;
use tempfile::NamedTempFile;

pub async fn write_hosts_elevated(content: &str) -> Result<(), String> {
    let hosts_path = super::path::get_hosts_path();

    // 1. 임시 파일에 내용 저장
    let mut temp_file = NamedTempFile::new()
        .map_err(|e| format!("Failed to create temp file: {}", e))?;

    temp_file.write_all(content.as_bytes())
        .map_err(|e| format!("Failed to write temp file: {}", e))?;

    let temp_path = temp_file.path().to_string_lossy().to_string();

    // 2. 플랫폼별 관리자 권한 복사
    #[cfg(target_os = "windows")]
    {
        write_hosts_windows(&temp_path, hosts_path).await
    }

    #[cfg(target_os = "linux")]
    {
        write_hosts_linux(&temp_path, hosts_path).await
    }

    #[cfg(target_os = "macos")]
    {
        write_hosts_macos(&temp_path, hosts_path).await
    }
}

#[cfg(target_os = "windows")]
async fn write_hosts_windows(temp_path: &str, hosts_path: &str) -> Result<(), String> {
    // PowerShell을 사용한 관리자 권한 복사
    let script = format!(
        r#"
        Start-Process powershell -Verb RunAs -Wait -ArgumentList '-Command', 'Copy-Item -Path "{}" -Destination "{}" -Force'
        "#,
        temp_path.replace("\\", "\\\\"),
        hosts_path.replace("\\", "\\\\")
    );

    let output = Command::new("powershell")
        .args(["-Command", &script])
        .output()
        .map_err(|e| format!("Failed to execute PowerShell: {}", e))?;

    if output.status.success() {
        Ok(())
    } else {
        let stderr = String::from_utf8_lossy(&output.stderr);
        Err(format!("Failed to copy hosts file: {}", stderr))
    }
}

#[cfg(target_os = "linux")]
async fn write_hosts_linux(temp_path: &str, hosts_path: &str) -> Result<(), String> {
    // pkexec 사용
    let output = Command::new("pkexec")
        .args(["cp", temp_path, hosts_path])
        .output()
        .map_err(|e| format!("Failed to execute pkexec: {}", e))?;

    if output.status.success() {
        Ok(())
    } else {
        let stderr = String::from_utf8_lossy(&output.stderr);
        Err(format!("Failed to copy hosts file: {}", stderr))
    }
}

#[cfg(target_os = "macos")]
async fn write_hosts_macos(temp_path: &str, hosts_path: &str) -> Result<(), String> {
    // osascript 사용
    let script = format!(
        r#"do shell script "cp '{}' '{}'" with administrator privileges"#,
        temp_path, hosts_path
    );

    let output = Command::new("osascript")
        .args(["-e", &script])
        .output()
        .map_err(|e| format!("Failed to execute osascript: {}", e))?;

    if output.status.success() {
        Ok(())
    } else {
        let stderr = String::from_utf8_lossy(&output.stderr);
        Err(format!("Failed to copy hosts file: {}", stderr))
    }
}
```

### DNS 캐시 플러시

```rust
// src-tauri/src/hosts/dns.rs

use std::process::Command;

pub async fn flush_dns_cache() -> Result<(), String> {
    #[cfg(target_os = "windows")]
    {
        let output = Command::new("ipconfig")
            .args(["/flushdns"])
            .output()
            .map_err(|e| format!("Failed to flush DNS: {}", e))?;

        if output.status.success() {
            Ok(())
        } else {
            Err("Failed to flush DNS cache".to_string())
        }
    }

    #[cfg(target_os = "linux")]
    {
        // systemd-resolved 사용 시스템
        let result = Command::new("systemd-resolve")
            .args(["--flush-caches"])
            .output();

        if result.is_err() {
            // nscd 사용 시스템
            let _ = Command::new("nscd")
                .args(["-i", "hosts"])
                .output();
        }

        Ok(())
    }

    #[cfg(target_os = "macos")]
    {
        let output = Command::new("dscacheutil")
            .args(["-flushcache"])
            .output()
            .map_err(|e| format!("Failed to flush DNS: {}", e))?;

        // killall mDNSResponder도 필요할 수 있음
        let _ = Command::new("killall")
            .args(["-HUP", "mDNSResponder"])
            .output();

        if output.status.success() {
            Ok(())
        } else {
            Err("Failed to flush DNS cache".to_string())
        }
    }
}
```

---

## 유효성 검사

### IP 주소 검증

```rust
// src-tauri/src/hosts/validation.rs

use std::net::{Ipv4Addr, Ipv6Addr};
use regex::Regex;

pub fn validate_ip(ip: &str) -> Result<(), String> {
    // IPv4 검증
    if ip.parse::<Ipv4Addr>().is_ok() {
        return Ok(());
    }

    // IPv6 검증
    if ip.parse::<Ipv6Addr>().is_ok() {
        return Ok(());
    }

    Err(format!("Invalid IP address: {}", ip))
}

pub fn validate_hostname(hostname: &str) -> Result<(), String> {
    // RFC 1123 호스트명 규칙
    let hostname_regex = Regex::new(
        r"^[a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?)*$"
    ).unwrap();

    if hostname.is_empty() {
        return Err("Hostname cannot be empty".to_string());
    }

    if hostname.len() > 253 {
        return Err("Hostname too long (max 253 characters)".to_string());
    }

    if !hostname_regex.is_match(hostname) {
        return Err(format!("Invalid hostname format: {}", hostname));
    }

    Ok(())
}

pub fn check_duplicates(entries: &[super::models::HostEntry]) -> Vec<super::models::ValidationWarning> {
    use std::collections::HashMap;

    let mut hostname_lines: HashMap<String, Vec<usize>> = HashMap::new();

    for entry in entries.iter().filter(|e| e.enabled) {
        hostname_lines
            .entry(entry.hostname.to_lowercase())
            .or_default()
            .push(entry.line_number);

        for alias in &entry.aliases {
            hostname_lines
                .entry(alias.to_lowercase())
                .or_default()
                .push(entry.line_number);
        }
    }

    hostname_lines
        .into_iter()
        .filter(|(_, lines)| lines.len() > 1)
        .map(|(hostname, lines)| super::models::ValidationWarning {
            warning_type: "duplicate".to_string(),
            message: format!("Duplicate hostname '{}' found on lines {:?}", hostname, lines),
            line_numbers: lines,
        })
        .collect()
}

pub fn validate_entry(entry: &super::models::HostEntry) -> super::models::ValidationResult {
    let mut errors = Vec::new();
    let warnings = Vec::new();

    // IP 검증
    if let Err(msg) = validate_ip(&entry.ip) {
        errors.push(super::models::ValidationError {
            field: "ip".to_string(),
            message: msg,
            value: entry.ip.clone(),
        });
    }

    // 호스트명 검증
    if let Err(msg) = validate_hostname(&entry.hostname) {
        errors.push(super::models::ValidationError {
            field: "hostname".to_string(),
            message: msg,
            value: entry.hostname.clone(),
        });
    }

    // 별칭 검증
    for alias in &entry.aliases {
        if let Err(msg) = validate_hostname(alias) {
            errors.push(super::models::ValidationError {
                field: "alias".to_string(),
                message: msg,
                value: alias.clone(),
            });
        }
    }

    super::models::ValidationResult {
        valid: errors.is_empty(),
        errors,
        warnings,
    }
}
```

---

## Tauri Commands

```rust
// src-tauri/src/hosts/commands.rs

use super::models::*;
use super::parser::parse_hosts_file;
use super::writer::serialize_hosts_entries;
use super::elevated::write_hosts_elevated;
use super::validation::{validate_entry, check_duplicates};
use super::dns::flush_dns_cache;
use super::path::{get_hosts_path, get_backup_dir};

#[tauri::command]
pub async fn read_hosts_file() -> Result<Vec<HostEntry>, String> {
    let hosts_path = get_hosts_path();

    let content = std::fs::read_to_string(hosts_path)
        .map_err(|e| format!("Failed to read hosts file: {}", e))?;

    Ok(parse_hosts_file(&content))
}

#[tauri::command]
pub async fn write_hosts_file(entries: Vec<HostEntry>) -> Result<bool, String> {
    // 1. 모든 엔트리 검증
    for entry in &entries {
        let result = validate_entry(entry);
        if !result.valid {
            let error_msgs: Vec<String> = result.errors
                .iter()
                .map(|e| e.message.clone())
                .collect();
            return Err(format!("Validation failed: {}", error_msgs.join(", ")));
        }
    }

    // 2. 백업 생성
    create_backup().await?;

    // 3. 직렬화
    let content = serialize_hosts_entries(&entries);

    // 4. 관리자 권한으로 저장
    write_hosts_elevated(&content).await?;

    Ok(true)
}

#[tauri::command]
pub async fn toggle_host_entry(id: String, enabled: bool) -> Result<bool, String> {
    let mut entries = read_hosts_file().await?;

    if let Some(entry) = entries.iter_mut().find(|e| e.id == id) {
        entry.enabled = enabled;
        write_hosts_file(entries).await?;
        Ok(true)
    } else {
        Err(format!("Entry not found: {}", id))
    }
}

#[tauri::command]
pub async fn add_host_entry(
    ip: String,
    hostname: String,
    comment: Option<String>
) -> Result<HostEntry, String> {
    let mut entries = read_hosts_file().await?;

    let mut new_entry = HostEntry::new(ip, hostname);
    new_entry.comment = comment;
    new_entry.line_number = entries.len() + 1;

    // 검증
    let result = validate_entry(&new_entry);
    if !result.valid {
        let error_msgs: Vec<String> = result.errors
            .iter()
            .map(|e| e.message.clone())
            .collect();
        return Err(format!("Validation failed: {}", error_msgs.join(", ")));
    }

    let entry_clone = new_entry.clone();
    entries.push(new_entry);

    write_hosts_file(entries).await?;

    Ok(entry_clone)
}

#[tauri::command]
pub async fn delete_host_entry(id: String) -> Result<bool, String> {
    let mut entries = read_hosts_file().await?;
    let original_len = entries.len();

    entries.retain(|e| e.id != id);

    if entries.len() == original_len {
        return Err(format!("Entry not found: {}", id));
    }

    write_hosts_file(entries).await?;
    Ok(true)
}

#[tauri::command]
pub async fn validate_hosts_entries(entries: Vec<HostEntry>) -> Result<ValidationResult, String> {
    let mut all_errors = Vec::new();

    // 각 엔트리 검증
    for entry in &entries {
        let result = validate_entry(entry);
        all_errors.extend(result.errors);
    }

    // 중복 검사
    let warnings = check_duplicates(&entries);

    Ok(ValidationResult {
        valid: all_errors.is_empty(),
        errors: all_errors,
        warnings,
    })
}

#[tauri::command]
pub async fn flush_dns() -> Result<bool, String> {
    flush_dns_cache().await?;
    Ok(true)
}

// 백업 관련
#[tauri::command]
pub async fn create_backup() -> Result<HostsBackup, String> {
    use chrono::Local;

    let hosts_path = get_hosts_path();
    let backup_dir = get_backup_dir();

    // 백업 디렉토리 생성
    std::fs::create_dir_all(&backup_dir)
        .map_err(|e| format!("Failed to create backup directory: {}", e))?;

    // 백업 파일명 생성
    let timestamp = Local::now().format("%Y%m%d_%H%M%S");
    let filename = format!("hosts_backup_{}.txt", timestamp);
    let backup_path = backup_dir.join(&filename);

    // 파일 복사
    std::fs::copy(hosts_path, &backup_path)
        .map_err(|e| format!("Failed to create backup: {}", e))?;

    // 메타데이터
    let metadata = std::fs::metadata(&backup_path)
        .map_err(|e| format!("Failed to read backup metadata: {}", e))?;

    let content = std::fs::read_to_string(&backup_path)
        .map_err(|e| format!("Failed to read backup: {}", e))?;

    let entries = parse_hosts_file(&content);

    Ok(HostsBackup {
        id: uuid::Uuid::new_v4().to_string(),
        filename,
        created_at: Local::now().to_rfc3339(),
        size: metadata.len(),
        entry_count: entries.len(),
    })
}

#[tauri::command]
pub async fn list_backups() -> Result<Vec<HostsBackup>, String> {
    let backup_dir = get_backup_dir();

    if !backup_dir.exists() {
        return Ok(Vec::new());
    }

    let mut backups = Vec::new();

    for entry in std::fs::read_dir(&backup_dir)
        .map_err(|e| format!("Failed to read backup directory: {}", e))?
    {
        let entry = entry.map_err(|e| e.to_string())?;
        let path = entry.path();

        if path.extension().map(|e| e == "txt").unwrap_or(false) {
            let metadata = std::fs::metadata(&path)
                .map_err(|e| e.to_string())?;

            let content = std::fs::read_to_string(&path)
                .unwrap_or_default();
            let entries = parse_hosts_file(&content);

            backups.push(HostsBackup {
                id: uuid::Uuid::new_v4().to_string(),
                filename: path.file_name()
                    .unwrap_or_default()
                    .to_string_lossy()
                    .to_string(),
                created_at: metadata.modified()
                    .map(|t| chrono::DateTime::<chrono::Local>::from(t).to_rfc3339())
                    .unwrap_or_default(),
                size: metadata.len(),
                entry_count: entries.len(),
            });
        }
    }

    // 최신순 정렬
    backups.sort_by(|a, b| b.created_at.cmp(&a.created_at));

    Ok(backups)
}

#[tauri::command]
pub async fn restore_backup(filename: String) -> Result<bool, String> {
    let backup_dir = get_backup_dir();
    let backup_path = backup_dir.join(&filename);

    if !backup_path.exists() {
        return Err(format!("Backup not found: {}", filename));
    }

    let content = std::fs::read_to_string(&backup_path)
        .map_err(|e| format!("Failed to read backup: {}", e))?;

    write_hosts_elevated(&content).await?;

    Ok(true)
}
```

---

## 프로필 관리

```rust
// src-tauri/src/hosts/profiles.rs

use super::models::*;
use chrono::Local;
use std::path::PathBuf;

fn get_profiles_path() -> PathBuf {
    let mut path = dirs::data_local_dir()
        .unwrap_or_else(|| PathBuf::from("."));
    path.push("devtoolkit");
    path.push("hosts_profiles.json");
    path
}

#[tauri::command]
pub async fn get_hosts_profiles() -> Result<Vec<HostsProfile>, String> {
    let profiles_path = get_profiles_path();

    if !profiles_path.exists() {
        return Ok(Vec::new());
    }

    let content = std::fs::read_to_string(&profiles_path)
        .map_err(|e| format!("Failed to read profiles: {}", e))?;

    serde_json::from_str(&content)
        .map_err(|e| format!("Failed to parse profiles: {}", e))
}

#[tauri::command]
pub async fn save_hosts_profile(name: String, description: Option<String>) -> Result<HostsProfile, String> {
    let entries = super::commands::read_hosts_file().await?;
    let mut profiles = get_hosts_profiles().await?;

    let now = Local::now().to_rfc3339();

    let new_profile = HostsProfile {
        id: uuid::Uuid::new_v4().to_string(),
        name,
        description,
        entries,
        created_at: now.clone(),
        updated_at: now,
    };

    profiles.push(new_profile.clone());

    // 저장
    let profiles_path = get_profiles_path();
    if let Some(parent) = profiles_path.parent() {
        std::fs::create_dir_all(parent)
            .map_err(|e| format!("Failed to create profiles directory: {}", e))?;
    }

    let content = serde_json::to_string_pretty(&profiles)
        .map_err(|e| format!("Failed to serialize profiles: {}", e))?;

    std::fs::write(&profiles_path, content)
        .map_err(|e| format!("Failed to save profiles: {}", e))?;

    Ok(new_profile)
}

#[tauri::command]
pub async fn apply_hosts_profile(profile_id: String) -> Result<bool, String> {
    let profiles = get_hosts_profiles().await?;

    let profile = profiles.iter()
        .find(|p| p.id == profile_id)
        .ok_or_else(|| format!("Profile not found: {}", profile_id))?;

    super::commands::write_hosts_file(profile.entries.clone()).await?;

    Ok(true)
}

#[tauri::command]
pub async fn delete_hosts_profile(profile_id: String) -> Result<bool, String> {
    let mut profiles = get_hosts_profiles().await?;
    let original_len = profiles.len();

    profiles.retain(|p| p.id != profile_id);

    if profiles.len() == original_len {
        return Err(format!("Profile not found: {}", profile_id));
    }

    let profiles_path = get_profiles_path();
    let content = serde_json::to_string_pretty(&profiles)
        .map_err(|e| format!("Failed to serialize profiles: {}", e))?;

    std::fs::write(&profiles_path, content)
        .map_err(|e| format!("Failed to save profiles: {}", e))?;

    Ok(true)
}
```

---

## UI 컴포넌트

### 페이지 레이아웃

```
┌─────────────────────────────────────────────────────────┐
│  Hosts Manager                          [Save] [Backup] │
├─────────────────────────────────────────────────────────┤
│  🔍 [Search by IP or hostname...]   [+ Add Entry]       │
│                                                          │
│  Profile: [Development ▼] [Apply] [Save As...]          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐│
│  │ ☑ │ IP Address      │ Hostname        │ Comment    ││
│  ├───┼─────────────────┼─────────────────┼────────────┤│
│  │ ✓ │ 127.0.0.1       │ localhost       │            ││
│  │ ✓ │ 192.168.1.100   │ dev.local       │ Dev server ││
│  │ ✗ │ 10.0.0.50       │ staging.api     │ Disabled   ││
│  │ ✓ │ ::1             │ localhost       │ IPv6       ││
│  └─────────────────────────────────────────────────────┘│
│                                                          │
│  ⚠️ Warning: Duplicate hostname 'localhost' detected     │
├─────────────────────────────────────────────────────────┤
│  [Flush DNS Cache]                     [Restore Backup] │
└─────────────────────────────────────────────────────────┘
```

### React 컴포넌트 구조

```
src/features/hosts/
├── HostsPage.tsx           # 메인 페이지
├── components/
│   ├── HostsTable.tsx      # 테이블 컴포넌트
│   ├── HostEntryRow.tsx    # 테이블 행
│   ├── AddEntryModal.tsx   # 추가 모달
│   ├── EditEntryModal.tsx  # 수정 모달
│   ├── ProfileSelector.tsx # 프로필 선택
│   ├── BackupList.tsx      # 백업 목록
│   └── ValidationAlert.tsx # 검증 경고
├── hooks/
│   ├── useHosts.ts         # hosts 데이터 관리
│   ├── useProfiles.ts      # 프로필 관리
│   └── useBackups.ts       # 백업 관리
└── types/
    └── index.ts            # 타입 정의
```

### useHosts 훅

```typescript
// src/features/hosts/hooks/useHosts.ts

import { useState, useEffect, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import type { HostEntry, ValidationResult } from '../types';

interface UseHostsReturn {
  entries: HostEntry[];
  loading: boolean;
  error: string | null;
  validation: ValidationResult | null;

  refresh: () => Promise<void>;
  addEntry: (ip: string, hostname: string, comment?: string) => Promise<void>;
  updateEntry: (entry: HostEntry) => Promise<void>;
  deleteEntry: (id: string) => Promise<void>;
  toggleEntry: (id: string, enabled: boolean) => Promise<void>;
  save: () => Promise<void>;
  flushDns: () => Promise<void>;
}

export function useHosts(): UseHostsReturn {
  const [entries, setEntries] = useState<HostEntry[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [validation, setValidation] = useState<ValidationResult | null>(null);
  const [hasChanges, setHasChanges] = useState(false);

  const refresh = useCallback(async () => {
    setLoading(true);
    setError(null);

    try {
      const data = await invoke<HostEntry[]>('read_hosts_file');
      setEntries(data);
      setHasChanges(false);

      // 검증 실행
      const result = await invoke<ValidationResult>('validate_hosts_entries', { entries: data });
      setValidation(result);
    } catch (err) {
      setError(err as string);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    refresh();
  }, [refresh]);

  const addEntry = useCallback(async (ip: string, hostname: string, comment?: string) => {
    try {
      const newEntry = await invoke<HostEntry>('add_host_entry', { ip, hostname, comment });
      setEntries(prev => [...prev, newEntry]);
      await refresh();
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, [refresh]);

  const updateEntry = useCallback(async (entry: HostEntry) => {
    setEntries(prev => prev.map(e => e.id === entry.id ? entry : e));
    setHasChanges(true);
  }, []);

  const deleteEntry = useCallback(async (id: string) => {
    try {
      await invoke('delete_host_entry', { id });
      setEntries(prev => prev.filter(e => e.id !== id));
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, []);

  const toggleEntry = useCallback(async (id: string, enabled: boolean) => {
    try {
      await invoke('toggle_host_entry', { id, enabled });
      setEntries(prev => prev.map(e =>
        e.id === id ? { ...e, enabled } : e
      ));
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, []);

  const save = useCallback(async () => {
    if (!hasChanges) return;

    try {
      await invoke('write_hosts_file', { entries });
      setHasChanges(false);
      await refresh();
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, [entries, hasChanges, refresh]);

  const flushDns = useCallback(async () => {
    try {
      await invoke('flush_dns');
    } catch (err) {
      setError(err as string);
      throw err;
    }
  }, []);

  return {
    entries,
    loading,
    error,
    validation,
    refresh,
    addEntry,
    updateEntry,
    deleteEntry,
    toggleEntry,
    save,
    flushDns,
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

    #[test]
    fn test_parse_simple_entry() {
        let content = "127.0.0.1\tlocalhost";
        let entries = parse_hosts_file(content);

        assert_eq!(entries.len(), 1);
        assert_eq!(entries[0].ip, "127.0.0.1");
        assert_eq!(entries[0].hostname, "localhost");
        assert!(entries[0].enabled);
    }

    #[test]
    fn test_parse_with_aliases() {
        let content = "127.0.0.1\tlocalhost\tlocal\tlocalhost.localdomain";
        let entries = parse_hosts_file(content);

        assert_eq!(entries.len(), 1);
        assert_eq!(entries[0].aliases.len(), 2);
        assert_eq!(entries[0].aliases[0], "local");
    }

    #[test]
    fn test_parse_disabled_entry() {
        let content = "# 192.168.1.100\tdev.local";
        let entries = parse_hosts_file(content);

        assert_eq!(entries.len(), 1);
        assert!(!entries[0].enabled);
    }

    #[test]
    fn test_parse_with_inline_comment() {
        let content = "192.168.1.100\tdev.local\t# Development server";
        let entries = parse_hosts_file(content);

        assert_eq!(entries.len(), 1);
        assert_eq!(entries[0].comment, Some("Development server".to_string()));
    }

    #[test]
    fn test_validate_ipv4() {
        assert!(validate_ip("127.0.0.1").is_ok());
        assert!(validate_ip("192.168.1.100").is_ok());
        assert!(validate_ip("256.1.1.1").is_err());
    }

    #[test]
    fn test_validate_ipv6() {
        assert!(validate_ip("::1").is_ok());
        assert!(validate_ip("fe80::1").is_ok());
        assert!(validate_ip("2001:db8::1").is_ok());
    }

    #[test]
    fn test_validate_hostname() {
        assert!(validate_hostname("localhost").is_ok());
        assert!(validate_hostname("dev.example.com").is_ok());
        assert!(validate_hostname("-invalid").is_err());
        assert!(validate_hostname("").is_err());
    }

    #[test]
    fn test_check_duplicates() {
        let entries = vec![
            HostEntry::new("127.0.0.1".to_string(), "localhost".to_string()),
            HostEntry::new("::1".to_string(), "localhost".to_string()),
        ];

        let warnings = check_duplicates(&entries);
        assert_eq!(warnings.len(), 1);
        assert!(warnings[0].message.contains("localhost"));
    }

    #[test]
    fn test_serialize_entries() {
        let entries = vec![
            HostEntry {
                id: "1".to_string(),
                ip: "127.0.0.1".to_string(),
                hostname: "localhost".to_string(),
                aliases: vec![],
                comment: None,
                enabled: true,
                line_number: 1,
            },
        ];

        let content = serialize_hosts_entries(&entries);
        assert!(content.contains("127.0.0.1\tlocalhost"));
    }
}
```

---

## 보안 고려사항

1. **권한 요청**: hosts 파일 수정 시 관리자 권한 필요
2. **백업 자동 생성**: 저장 전 항상 백업 생성
3. **입력 검증**: IP 및 호스트명 철저히 검증
4. **시스템 엔트리 보호**: localhost 등 기본 엔트리 삭제 방지
5. **원자적 저장**: 임시 파일 → 관리자 권한 복사로 데이터 손실 방지

---

## 참고 자료

- [hosts (file) - Wikipedia](https://en.wikipedia.org/wiki/Hosts_(file))
- [RFC 952 - DOD Internet Host Table Specification](https://tools.ietf.org/html/rfc952)
- [RFC 1123 - Requirements for Internet Hosts](https://tools.ietf.org/html/rfc1123)
