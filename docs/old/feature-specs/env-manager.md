# Env Manager 기능 명세서

> 프로젝트 환경변수 파일(.env) 관리 및 비교 도구

## 개요

Env Manager는 프로젝트의 `.env` 파일들을 시각적으로 관리하고, 환경별 설정을 비교하며, 민감 정보를 안전하게 처리하는 기능입니다.

**주요 사용 사례:**
- 여러 `.env` 파일 간 차이점 확인
- `.env.example` 자동 생성
- 민감 정보(API Key, Secret) 마스킹
- 환경변수 값 빠른 전환

---

## 요구사항

### 기능 요구사항

| ID | 기능 | 설명 | MVP |
|----|------|------|-----|
| E-01 | 프로젝트 스캔 | 디렉토리에서 .env 파일 자동 탐지 | ✅ |
| E-02 | 변수 목록 조회 | .env 파일의 KEY=VALUE 목록 표시 | ✅ |
| E-03 | 변수 추가 | 새로운 환경변수 추가 | ✅ |
| E-04 | 변수 수정 | 기존 환경변수 값 수정 | ✅ |
| E-05 | 변수 삭제 | 환경변수 삭제 | ✅ |
| E-06 | 민감 정보 감지 | API_KEY, SECRET 등 자동 감지 및 마스킹 | ✅ |
| E-07 | 파일 비교 | 두 .env 파일 diff 뷰 | ✅ |
| E-08 | .env.example 생성 | 값을 제외한 키만 내보내기 | ✅ |
| E-09 | 검색/필터 | 키 이름으로 필터링 | ✅ |
| E-10 | 환경 전환 | 환경별 파일 빠른 전환 | ⬜ |
| E-11 | 주석 보존 | 파일 수정 시 주석 유지 | ⬜ |
| E-12 | 변수 참조 해석 | ${VAR} 참조 표시 | ⬜ |
| E-13 | 최근 프로젝트 | 최근 열어본 프로젝트 목록 | ⬜ |
| E-14 | 드래그앤드롭 | 파일/폴더 드래그앤드롭 열기 | ⬜ |

### 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| 인코딩 | UTF-8 지원 |
| 성능 | 1000개 변수 1초 내 로드 |
| 보안 | 민감 정보 클립보드 복사 시 경고 |
| 저장 | 변경 시 자동 저장 옵션 |

---

## 데이터 모델

### TypeScript 인터페이스

```typescript
// src/types/env.ts

// .env 파일 정보
export interface EnvFile {
  path: string;              // 절대 경로
  filename: string;          // ".env", ".env.local", ".env.production"
  directory: string;         // 상위 디렉토리
  variables: EnvVariable[];
  comments: EnvComment[];    // 파일 내 주석들
  lastModified: string;      // ISO 8601
  size: number;              // bytes
}

// 단일 환경변수
export interface EnvVariable {
  id: string;                // UUID
  key: string;               // 변수명
  value: string;             // 값
  isSensitive: boolean;      // 민감 정보 여부
  lineNumber: number;        // 원본 파일 라인 번호
  comment: string | null;    // 인라인 주석
  references: string[];      // ${VAR} 참조하는 다른 변수들
}

// 주석 라인
export interface EnvComment {
  lineNumber: number;
  content: string;
}

// 두 파일 비교 결과
export interface EnvComparison {
  file1: EnvFileInfo;
  file2: EnvFileInfo;
  onlyInFirst: EnvVariable[];   // file1에만 있는 변수
  onlyInSecond: EnvVariable[];  // file2에만 있는 변수
  different: DiffVariable[];     // 값이 다른 변수
  same: EnvVariable[];           // 동일한 변수
}

export interface EnvFileInfo {
  path: string;
  filename: string;
}

export interface DiffVariable {
  key: string;
  value1: string;
  value2: string;
  isSensitive: boolean;
}

// 프로젝트 스캔 결과
export interface ProjectScan {
  directory: string;
  envFiles: EnvFile[];
  hasGitIgnore: boolean;
  isEnvIgnored: boolean;       // .env가 .gitignore에 있는지
}

// 내보내기 옵션
export interface ExportOptions {
  includeComments: boolean;
  placeholderStyle: 'empty' | 'description' | 'type';
  // empty: KEY=
  // description: KEY=your_api_key_here
  // type: KEY=<string>
}
```

### Rust 구조체

```rust
// src-tauri/src/env/models.rs

use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct EnvFile {
    pub path: String,
    pub filename: String,
    pub directory: String,
    pub variables: Vec<EnvVariable>,
    pub comments: Vec<EnvComment>,
    pub last_modified: String,
    pub size: u64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct EnvVariable {
    pub id: String,
    pub key: String,
    pub value: String,
    pub is_sensitive: bool,
    pub line_number: usize,
    pub comment: Option<String>,
    pub references: Vec<String>,
}

impl EnvVariable {
    pub fn new(key: String, value: String, line_number: usize) -> Self {
        let is_sensitive = Self::detect_sensitive(&key, &value);
        let references = Self::extract_references(&value);

        Self {
            id: Uuid::new_v4().to_string(),
            key,
            value,
            is_sensitive,
            line_number,
            comment: None,
            references,
        }
    }

    fn detect_sensitive(key: &str, value: &str) -> bool {
        let key_lower = key.to_lowercase();

        // 키 이름 기반 감지
        let sensitive_keywords = [
            "key", "secret", "password", "passwd", "pwd",
            "token", "auth", "credential", "private",
            "api_key", "apikey", "access_key", "secret_key",
        ];

        if sensitive_keywords.iter().any(|kw| key_lower.contains(kw)) {
            return true;
        }

        // 값 패턴 기반 감지
        // 긴 랜덤 문자열 (API 키 형태)
        if value.len() > 20 && value.chars().all(|c| c.is_alphanumeric() || c == '-' || c == '_') {
            return true;
        }

        // JWT 형태
        if value.starts_with("eyJ") && value.contains('.') {
            return true;
        }

        false
    }

    fn extract_references(value: &str) -> Vec<String> {
        use regex::Regex;

        let re = Regex::new(r"\$\{([A-Z_][A-Z0-9_]*)\}").unwrap();

        re.captures_iter(value)
            .filter_map(|cap| cap.get(1))
            .map(|m| m.as_str().to_string())
            .collect()
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct EnvComment {
    pub line_number: usize,
    pub content: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct EnvComparison {
    pub file1: EnvFileInfo,
    pub file2: EnvFileInfo,
    pub only_in_first: Vec<EnvVariable>,
    pub only_in_second: Vec<EnvVariable>,
    pub different: Vec<DiffVariable>,
    pub same: Vec<EnvVariable>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct EnvFileInfo {
    pub path: String,
    pub filename: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct DiffVariable {
    pub key: String,
    pub value1: String,
    pub value2: String,
    pub is_sensitive: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ProjectScan {
    pub directory: String,
    pub env_files: Vec<EnvFile>,
    pub has_git_ignore: bool,
    pub is_env_ignored: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ExportOptions {
    pub include_comments: bool,
    pub placeholder_style: String, // "empty", "description", "type"
}
```

---

## .env 파일 형식

### 표준 형식

```bash
# 주석 라인
KEY=value
KEY_WITH_QUOTES="value with spaces"
KEY_WITH_SINGLE_QUOTES='single quoted'

# 빈 값
EMPTY_VALUE=

# 변수 참조
DATABASE_URL=postgres://${DB_USER}:${DB_PASS}@localhost:5432/db

# 인라인 주석
API_KEY=abc123 # Production key

# 여러 줄 값 (따옴표 필요)
MULTILINE="line1
line2
line3"
```

### 파싱 규칙

1. `#`로 시작하는 라인: 주석
2. 빈 라인: 무시
3. `KEY=VALUE` 형식
4. 따옴표(", ')는 값에서 제거
5. `#` 이후 인라인 주석 (따옴표 밖에서만)
6. `${VAR}` 형태의 변수 참조

---

## 파일 파싱

```rust
// src-tauri/src/env/parser.rs

use super::models::{EnvFile, EnvVariable, EnvComment};
use std::path::Path;
use chrono::{DateTime, Local};

pub fn parse_env_file(path: &str) -> Result<EnvFile, String> {
    let path_obj = Path::new(path);

    let content = std::fs::read_to_string(path)
        .map_err(|e| format!("Failed to read file: {}", e))?;

    let metadata = std::fs::metadata(path)
        .map_err(|e| format!("Failed to read metadata: {}", e))?;

    let last_modified = metadata.modified()
        .map(|t| DateTime::<Local>::from(t).to_rfc3339())
        .unwrap_or_default();

    let filename = path_obj.file_name()
        .map(|n| n.to_string_lossy().to_string())
        .unwrap_or_default();

    let directory = path_obj.parent()
        .map(|p| p.to_string_lossy().to_string())
        .unwrap_or_default();

    let (variables, comments) = parse_content(&content);

    Ok(EnvFile {
        path: path.to_string(),
        filename,
        directory,
        variables,
        comments,
        last_modified,
        size: metadata.len(),
    })
}

fn parse_content(content: &str) -> (Vec<EnvVariable>, Vec<EnvComment>) {
    let mut variables = Vec::new();
    let mut comments = Vec::new();

    for (index, line) in content.lines().enumerate() {
        let line_number = index + 1;
        let trimmed = line.trim();

        // 빈 줄 스킵
        if trimmed.is_empty() {
            continue;
        }

        // 주석 라인
        if trimmed.starts_with('#') {
            comments.push(EnvComment {
                line_number,
                content: trimmed[1..].trim().to_string(),
            });
            continue;
        }

        // KEY=VALUE 파싱
        if let Some(var) = parse_variable_line(trimmed, line_number) {
            variables.push(var);
        }
    }

    (variables, comments)
}

fn parse_variable_line(line: &str, line_number: usize) -> Option<EnvVariable> {
    // 첫 번째 = 위치 찾기
    let eq_pos = line.find('=')?;

    let key = line[..eq_pos].trim().to_string();
    let value_part = line[eq_pos + 1..].trim();

    // 키 유효성 검사 (영문, 숫자, 언더스코어만)
    if !is_valid_key(&key) {
        return None;
    }

    // 값과 인라인 주석 분리
    let (value, comment) = parse_value_and_comment(value_part);

    let mut var = EnvVariable::new(key, value, line_number);
    var.comment = comment;

    Some(var)
}

fn is_valid_key(key: &str) -> bool {
    if key.is_empty() {
        return false;
    }

    let first_char = key.chars().next().unwrap();
    if !first_char.is_ascii_alphabetic() && first_char != '_' {
        return false;
    }

    key.chars().all(|c| c.is_ascii_alphanumeric() || c == '_')
}

fn parse_value_and_comment(value_part: &str) -> (String, Option<String>) {
    let trimmed = value_part.trim();

    // 따옴표로 시작하는 경우
    if trimmed.starts_with('"') {
        return parse_quoted_value(trimmed, '"');
    }
    if trimmed.starts_with('\'') {
        return parse_quoted_value(trimmed, '\'');
    }

    // 따옴표 없는 경우 - 인라인 주석 확인
    if let Some(hash_pos) = trimmed.find('#') {
        let value = trimmed[..hash_pos].trim().to_string();
        let comment = trimmed[hash_pos + 1..].trim().to_string();
        if comment.is_empty() {
            (value, None)
        } else {
            (value, Some(comment))
        }
    } else {
        (trimmed.to_string(), None)
    }
}

fn parse_quoted_value(s: &str, quote: char) -> (String, Option<String>) {
    let chars: Vec<char> = s.chars().collect();

    if chars.len() < 2 {
        return (String::new(), None);
    }

    // 닫는 따옴표 찾기
    let mut end_pos = 1;
    let mut escaped = false;

    for i in 1..chars.len() {
        if escaped {
            escaped = false;
            continue;
        }

        if chars[i] == '\\' {
            escaped = true;
            continue;
        }

        if chars[i] == quote {
            end_pos = i;
            break;
        }
    }

    let value: String = chars[1..end_pos].iter().collect();

    // 닫는 따옴표 이후 인라인 주석 확인
    let after_quote: String = chars[end_pos + 1..].iter().collect();
    let after_trimmed = after_quote.trim();

    let comment = if after_trimmed.starts_with('#') {
        let c = after_trimmed[1..].trim();
        if c.is_empty() { None } else { Some(c.to_string()) }
    } else {
        None
    };

    (value, comment)
}
```

---

## 파일 쓰기

```rust
// src-tauri/src/env/writer.rs

use super::models::{EnvFile, EnvVariable, EnvComment};

pub fn serialize_env_file(env_file: &EnvFile) -> String {
    let mut lines = Vec::new();

    // 변수와 주석을 라인 번호 순으로 정렬
    let mut items: Vec<EnvLineItem> = Vec::new();

    for var in &env_file.variables {
        items.push(EnvLineItem::Variable(var.clone()));
    }

    for comment in &env_file.comments {
        items.push(EnvLineItem::Comment(comment.clone()));
    }

    items.sort_by_key(|item| item.line_number());

    // 직렬화
    for item in items {
        match item {
            EnvLineItem::Variable(var) => {
                lines.push(format_variable(&var));
            }
            EnvLineItem::Comment(comment) => {
                lines.push(format!("# {}", comment.content));
            }
        }
    }

    lines.join("\n")
}

#[derive(Clone)]
enum EnvLineItem {
    Variable(EnvVariable),
    Comment(EnvComment),
}

impl EnvLineItem {
    fn line_number(&self) -> usize {
        match self {
            EnvLineItem::Variable(v) => v.line_number,
            EnvLineItem::Comment(c) => c.line_number,
        }
    }
}

fn format_variable(var: &EnvVariable) -> String {
    let value = if needs_quotes(&var.value) {
        format!("\"{}\"", escape_value(&var.value))
    } else {
        var.value.clone()
    };

    let mut line = format!("{}={}", var.key, value);

    if let Some(ref comment) = var.comment {
        line = format!("{} # {}", line, comment);
    }

    line
}

fn needs_quotes(value: &str) -> bool {
    // 공백, 특수문자, 따옴표 포함 시 따옴표 필요
    value.contains(' ') ||
    value.contains('#') ||
    value.contains('"') ||
    value.contains('\'') ||
    value.contains('\n') ||
    value.contains('\t')
}

fn escape_value(value: &str) -> String {
    value
        .replace('\\', "\\\\")
        .replace('"', "\\\"")
        .replace('\n', "\\n")
        .replace('\t', "\\t")
}
```

---

## 프로젝트 스캔

```rust
// src-tauri/src/env/scanner.rs

use super::models::{EnvFile, ProjectScan};
use super::parser::parse_env_file;
use std::path::Path;
use walkdir::WalkDir;

pub fn scan_directory(directory: &str) -> Result<ProjectScan, String> {
    let dir_path = Path::new(directory);

    if !dir_path.is_dir() {
        return Err(format!("Not a directory: {}", directory));
    }

    let mut env_files = Vec::new();

    // .env 파일 패턴들
    let env_patterns = [
        ".env",
        ".env.local",
        ".env.development",
        ".env.development.local",
        ".env.test",
        ".env.test.local",
        ".env.production",
        ".env.production.local",
        ".env.staging",
        ".env.example",
        ".env.sample",
    ];

    // 루트 디렉토리에서만 .env 파일 찾기 (재귀 X)
    for entry in WalkDir::new(directory)
        .max_depth(1)
        .into_iter()
        .filter_map(|e| e.ok())
    {
        let path = entry.path();

        if !path.is_file() {
            continue;
        }

        let filename = path.file_name()
            .map(|n| n.to_string_lossy().to_string())
            .unwrap_or_default();

        // .env로 시작하는 파일 찾기
        if env_patterns.iter().any(|p| filename == *p) ||
           filename.starts_with(".env.")
        {
            if let Ok(env_file) = parse_env_file(&path.to_string_lossy()) {
                env_files.push(env_file);
            }
        }
    }

    // 파일명 순 정렬
    env_files.sort_by(|a, b| a.filename.cmp(&b.filename));

    // .gitignore 확인
    let gitignore_path = dir_path.join(".gitignore");
    let (has_git_ignore, is_env_ignored) = if gitignore_path.exists() {
        let content = std::fs::read_to_string(&gitignore_path)
            .unwrap_or_default();
        let is_ignored = content.lines()
            .any(|line| {
                let trimmed = line.trim();
                trimmed == ".env" ||
                trimmed == ".env*" ||
                trimmed == ".env.*" ||
                trimmed == "*.env"
            });
        (true, is_ignored)
    } else {
        (false, false)
    };

    Ok(ProjectScan {
        directory: directory.to_string(),
        env_files,
        has_git_ignore,
        is_env_ignored,
    })
}

// 하위 디렉토리 포함 스캔 (선택적)
pub fn scan_directory_recursive(directory: &str, max_depth: usize) -> Result<Vec<EnvFile>, String> {
    let dir_path = Path::new(directory);

    if !dir_path.is_dir() {
        return Err(format!("Not a directory: {}", directory));
    }

    let mut env_files = Vec::new();

    // node_modules, .git 등 제외
    let excluded_dirs = ["node_modules", ".git", "vendor", "target", "dist", "build"];

    for entry in WalkDir::new(directory)
        .max_depth(max_depth)
        .into_iter()
        .filter_entry(|e| {
            let name = e.file_name().to_string_lossy();
            !excluded_dirs.iter().any(|ex| name == *ex)
        })
        .filter_map(|e| e.ok())
    {
        let path = entry.path();

        if !path.is_file() {
            continue;
        }

        let filename = path.file_name()
            .map(|n| n.to_string_lossy().to_string())
            .unwrap_or_default();

        if filename.starts_with(".env") {
            if let Ok(env_file) = parse_env_file(&path.to_string_lossy()) {
                env_files.push(env_file);
            }
        }
    }

    Ok(env_files)
}
```

---

## 파일 비교

```rust
// src-tauri/src/env/comparison.rs

use super::models::{EnvFile, EnvVariable, EnvComparison, EnvFileInfo, DiffVariable};
use std::collections::HashMap;

pub fn compare_env_files(file1: &EnvFile, file2: &EnvFile) -> EnvComparison {
    // 키로 인덱싱
    let map1: HashMap<&str, &EnvVariable> = file1.variables
        .iter()
        .map(|v| (v.key.as_str(), v))
        .collect();

    let map2: HashMap<&str, &EnvVariable> = file2.variables
        .iter()
        .map(|v| (v.key.as_str(), v))
        .collect();

    let mut only_in_first = Vec::new();
    let mut only_in_second = Vec::new();
    let mut different = Vec::new();
    let mut same = Vec::new();

    // file1의 변수들 검사
    for var in &file1.variables {
        match map2.get(var.key.as_str()) {
            Some(var2) => {
                if var.value == var2.value {
                    same.push(var.clone());
                } else {
                    different.push(DiffVariable {
                        key: var.key.clone(),
                        value1: var.value.clone(),
                        value2: var2.value.clone(),
                        is_sensitive: var.is_sensitive || var2.is_sensitive,
                    });
                }
            }
            None => {
                only_in_first.push(var.clone());
            }
        }
    }

    // file2에만 있는 변수 찾기
    for var in &file2.variables {
        if !map1.contains_key(var.key.as_str()) {
            only_in_second.push(var.clone());
        }
    }

    EnvComparison {
        file1: EnvFileInfo {
            path: file1.path.clone(),
            filename: file1.filename.clone(),
        },
        file2: EnvFileInfo {
            path: file2.path.clone(),
            filename: file2.filename.clone(),
        },
        only_in_first,
        only_in_second,
        different,
        same,
    }
}
```

---

## .env.example 생성

```rust
// src-tauri/src/env/export.rs

use super::models::{EnvFile, EnvVariable, ExportOptions};

pub fn generate_env_example(env_file: &EnvFile, options: &ExportOptions) -> String {
    let mut lines = Vec::new();

    // 헤더 주석
    lines.push("# Environment Variables".to_string());
    lines.push(format!("# Generated from: {}", env_file.filename));
    lines.push(format!("# Date: {}", chrono::Local::now().format("%Y-%m-%d %H:%M:%S")));
    lines.push(String::new());

    // 원본 주석 포함 (옵션)
    if options.include_comments {
        for comment in &env_file.comments {
            lines.push(format!("# {}", comment.content));
        }
        if !env_file.comments.is_empty() {
            lines.push(String::new());
        }
    }

    // 변수들
    for var in &env_file.variables {
        let placeholder = generate_placeholder(var, &options.placeholder_style);
        lines.push(format!("{}={}", var.key, placeholder));
    }

    lines.join("\n")
}

fn generate_placeholder(var: &EnvVariable, style: &str) -> String {
    match style {
        "empty" => String::new(),

        "description" => {
            // 키 이름에서 설명 생성
            let desc = var.key
                .replace('_', " ")
                .to_lowercase();
            format!("<your {} here>", desc)
        }

        "type" => {
            // 값에서 타입 추론
            let type_hint = infer_type(&var.value);
            format!("<{}>", type_hint)
        }

        _ => String::new(),
    }
}

fn infer_type(value: &str) -> &'static str {
    // 숫자
    if value.parse::<i64>().is_ok() {
        return "number";
    }

    if value.parse::<f64>().is_ok() {
        return "number";
    }

    // 불린
    let lower = value.to_lowercase();
    if lower == "true" || lower == "false" {
        return "boolean";
    }

    // URL
    if value.starts_with("http://") || value.starts_with("https://") {
        return "url";
    }

    // 이메일 패턴
    if value.contains('@') && value.contains('.') {
        return "email";
    }

    // 기본
    "string"
}
```

---

## Tauri Commands

```rust
// src-tauri/src/env/commands.rs

use super::models::*;
use super::parser::parse_env_file;
use super::writer::serialize_env_file;
use super::scanner::{scan_directory, scan_directory_recursive};
use super::comparison::compare_env_files;
use super::export::generate_env_example;

#[tauri::command]
pub async fn scan_env_files(directory: String) -> Result<ProjectScan, String> {
    scan_directory(&directory)
}

#[tauri::command]
pub async fn scan_env_files_recursive(
    directory: String,
    max_depth: Option<usize>
) -> Result<Vec<EnvFile>, String> {
    scan_directory_recursive(&directory, max_depth.unwrap_or(5))
}

#[tauri::command]
pub async fn read_env_file(path: String) -> Result<EnvFile, String> {
    parse_env_file(&path)
}

#[tauri::command]
pub async fn write_env_file(path: String, variables: Vec<EnvVariable>) -> Result<bool, String> {
    // 기존 파일에서 주석 가져오기
    let existing = parse_env_file(&path).ok();

    let env_file = EnvFile {
        path: path.clone(),
        filename: std::path::Path::new(&path)
            .file_name()
            .map(|n| n.to_string_lossy().to_string())
            .unwrap_or_default(),
        directory: std::path::Path::new(&path)
            .parent()
            .map(|p| p.to_string_lossy().to_string())
            .unwrap_or_default(),
        variables,
        comments: existing.map(|e| e.comments).unwrap_or_default(),
        last_modified: chrono::Local::now().to_rfc3339(),
        size: 0,
    };

    let content = serialize_env_file(&env_file);

    std::fs::write(&path, content)
        .map_err(|e| format!("Failed to write file: {}", e))?;

    Ok(true)
}

#[tauri::command]
pub async fn add_env_variable(
    path: String,
    key: String,
    value: String,
    comment: Option<String>
) -> Result<EnvVariable, String> {
    let mut env_file = parse_env_file(&path)?;

    // 중복 키 확인
    if env_file.variables.iter().any(|v| v.key == key) {
        return Err(format!("Variable '{}' already exists", key));
    }

    let line_number = env_file.variables
        .last()
        .map(|v| v.line_number + 1)
        .unwrap_or(1);

    let mut new_var = EnvVariable::new(key, value, line_number);
    new_var.comment = comment;

    let var_clone = new_var.clone();
    env_file.variables.push(new_var);

    let content = serialize_env_file(&env_file);
    std::fs::write(&path, content)
        .map_err(|e| format!("Failed to write file: {}", e))?;

    Ok(var_clone)
}

#[tauri::command]
pub async fn update_env_variable(
    path: String,
    key: String,
    value: String
) -> Result<bool, String> {
    let mut env_file = parse_env_file(&path)?;

    let var = env_file.variables
        .iter_mut()
        .find(|v| v.key == key)
        .ok_or_else(|| format!("Variable '{}' not found", key))?;

    var.value = value.clone();
    var.is_sensitive = EnvVariable::new(key, value, 0).is_sensitive;

    let content = serialize_env_file(&env_file);
    std::fs::write(&path, content)
        .map_err(|e| format!("Failed to write file: {}", e))?;

    Ok(true)
}

#[tauri::command]
pub async fn delete_env_variable(path: String, key: String) -> Result<bool, String> {
    let mut env_file = parse_env_file(&path)?;

    let original_len = env_file.variables.len();
    env_file.variables.retain(|v| v.key != key);

    if env_file.variables.len() == original_len {
        return Err(format!("Variable '{}' not found", key));
    }

    let content = serialize_env_file(&env_file);
    std::fs::write(&path, content)
        .map_err(|e| format!("Failed to write file: {}", e))?;

    Ok(true)
}

#[tauri::command]
pub async fn compare_env_files_cmd(
    path1: String,
    path2: String
) -> Result<EnvComparison, String> {
    let file1 = parse_env_file(&path1)?;
    let file2 = parse_env_file(&path2)?;

    Ok(compare_env_files(&file1, &file2))
}

#[tauri::command]
pub async fn export_env_example(
    source_path: String,
    target_path: String,
    options: ExportOptions
) -> Result<bool, String> {
    let env_file = parse_env_file(&source_path)?;
    let content = generate_env_example(&env_file, &options);

    std::fs::write(&target_path, content)
        .map_err(|e| format!("Failed to write file: {}", e))?;

    Ok(true)
}

#[tauri::command]
pub async fn get_sensitive_variables(path: String) -> Result<Vec<String>, String> {
    let env_file = parse_env_file(&path)?;

    let sensitive_keys: Vec<String> = env_file.variables
        .iter()
        .filter(|v| v.is_sensitive)
        .map(|v| v.key.clone())
        .collect();

    Ok(sensitive_keys)
}
```

---

## UI 컴포넌트

### 페이지 레이아웃

```
┌─────────────────────────────────────────────────────────┐
│  Env Manager                              [Open Folder] │
├─────────────────────────────────────────────────────────┤
│  📁 /path/to/project                                    │
│                                                          │
│  Files: [.env ▼] [.env.local] [.env.production]        │
│                                                          │
│  [Compare ↔️] [Export .example]          🔍 [Search...] │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐│
│  │ Key                 │ Value           │ 🔒 │ Actions││
│  ├─────────────────────┼─────────────────┼────┼────────┤│
│  │ DATABASE_URL        │ postgres://...  │    │ ✏️ 🗑️  ││
│  │ API_KEY             │ ●●●●●●●●●●●●●●  │ 🔒 │ 👁️ ✏️ 🗑️││
│  │ DEBUG               │ true            │    │ ✏️ 🗑️  ││
│  │ PORT                │ 3000            │    │ ✏️ 🗑️  ││
│  └─────────────────────────────────────────────────────┘│
│                                                          │
│  [+ Add Variable]                                        │
├─────────────────────────────────────────────────────────┤
│  ⚠️ .env is not in .gitignore!                          │
└─────────────────────────────────────────────────────────┘
```

### 비교 뷰

```
┌─────────────────────────────────────────────────────────┐
│  Compare: .env.development  ↔️  .env.production          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  🟢 Same (3)      🔴 Different (2)      ⬜ Missing (1)  │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐│
│  │ Key          │ .env.development │ .env.production  ││
│  ├──────────────┼──────────────────┼──────────────────┤│
│  │ 🔴 API_URL   │ localhost:3000   │ api.example.com  ││
│  │ 🔴 DEBUG     │ true             │ false            ││
│  │ ⬜ SENTRY_DSN│ -                │ https://...      ││
│  │ 🟢 PORT      │ 3000             │ 3000             ││
│  └─────────────────────────────────────────────────────┘│
│                                                          │
│  [Copy Missing to Development] [Sync Values]            │
└─────────────────────────────────────────────────────────┘
```

### React 컴포넌트 구조

```
src/features/env/
├── EnvPage.tsx              # 메인 페이지
├── components/
│   ├── EnvFileList.tsx      # 파일 탭 목록
│   ├── EnvVariableTable.tsx # 변수 테이블
│   ├── EnvVariableRow.tsx   # 테이블 행
│   ├── AddVariableModal.tsx # 추가 모달
│   ├── EditVariableModal.tsx# 수정 모달
│   ├── CompareView.tsx      # 비교 뷰
│   ├── ExportModal.tsx      # 내보내기 모달
│   └── SensitiveValue.tsx   # 민감 정보 마스킹
├── hooks/
│   ├── useEnvFiles.ts       # 파일 관리
│   ├── useEnvVariables.ts   # 변수 관리
│   └── useEnvComparison.ts  # 비교 기능
└── types/
    └── index.ts             # 타입 정의
```

### useEnvFiles 훅

```typescript
// src/features/env/hooks/useEnvFiles.ts

import { useState, useCallback } from 'react';
import { invoke } from '@tauri-apps/api/core';
import { open } from '@tauri-apps/plugin-dialog';
import type { ProjectScan, EnvFile } from '../types';

interface UseEnvFilesReturn {
  projectPath: string | null;
  scan: ProjectScan | null;
  selectedFile: EnvFile | null;
  loading: boolean;
  error: string | null;

  openFolder: () => Promise<void>;
  selectFile: (filename: string) => void;
  refresh: () => Promise<void>;
}

export function useEnvFiles(): UseEnvFilesReturn {
  const [projectPath, setProjectPath] = useState<string | null>(null);
  const [scan, setScan] = useState<ProjectScan | null>(null);
  const [selectedFile, setSelectedFile] = useState<EnvFile | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const openFolder = useCallback(async () => {
    try {
      const selected = await open({
        directory: true,
        multiple: false,
        title: 'Select Project Folder',
      });

      if (selected && typeof selected === 'string') {
        setProjectPath(selected);
        setLoading(true);

        const result = await invoke<ProjectScan>('scan_env_files', {
          directory: selected,
        });

        setScan(result);

        // 첫 번째 파일 자동 선택
        if (result.envFiles.length > 0) {
          setSelectedFile(result.envFiles[0]);
        }
      }
    } catch (err) {
      setError(err as string);
    } finally {
      setLoading(false);
    }
  }, []);

  const selectFile = useCallback((filename: string) => {
    if (!scan) return;

    const file = scan.envFiles.find(f => f.filename === filename);
    if (file) {
      setSelectedFile(file);
    }
  }, [scan]);

  const refresh = useCallback(async () => {
    if (!projectPath) return;

    setLoading(true);
    try {
      const result = await invoke<ProjectScan>('scan_env_files', {
        directory: projectPath,
      });

      setScan(result);

      // 선택된 파일 갱신
      if (selectedFile) {
        const updated = result.envFiles.find(
          f => f.filename === selectedFile.filename
        );
        if (updated) {
          setSelectedFile(updated);
        }
      }
    } catch (err) {
      setError(err as string);
    } finally {
      setLoading(false);
    }
  }, [projectPath, selectedFile]);

  return {
    projectPath,
    scan,
    selectedFile,
    loading,
    error,
    openFolder,
    selectFile,
    refresh,
  };
}
```

### SensitiveValue 컴포넌트

```typescript
// src/features/env/components/SensitiveValue.tsx

import { useState } from 'react';

interface SensitiveValueProps {
  value: string;
  isSensitive: boolean;
}

export function SensitiveValue({ value, isSensitive }: SensitiveValueProps) {
  const [revealed, setRevealed] = useState(false);

  if (!isSensitive) {
    return <span className="font-mono">{value}</span>;
  }

  const maskedValue = '•'.repeat(Math.min(value.length, 20));

  return (
    <div className="flex items-center gap-2">
      <span className="font-mono">
        {revealed ? value : maskedValue}
      </span>
      <button
        onClick={() => setRevealed(!revealed)}
        className="btn btn-ghost btn-xs"
        title={revealed ? 'Hide' : 'Show'}
      >
        {revealed ? '🙈' : '👁️'}
      </button>
    </div>
  );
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
    fn test_parse_simple_env() {
        let content = "KEY=value\nANOTHER=123";
        let (vars, _) = parse_content(content);

        assert_eq!(vars.len(), 2);
        assert_eq!(vars[0].key, "KEY");
        assert_eq!(vars[0].value, "value");
        assert_eq!(vars[1].key, "ANOTHER");
        assert_eq!(vars[1].value, "123");
    }

    #[test]
    fn test_parse_quoted_value() {
        let content = r#"KEY="value with spaces""#;
        let (vars, _) = parse_content(content);

        assert_eq!(vars.len(), 1);
        assert_eq!(vars[0].value, "value with spaces");
    }

    #[test]
    fn test_parse_with_comment() {
        let content = "# This is a comment\nKEY=value";
        let (vars, comments) = parse_content(content);

        assert_eq!(vars.len(), 1);
        assert_eq!(comments.len(), 1);
        assert_eq!(comments[0].content, "This is a comment");
    }

    #[test]
    fn test_parse_inline_comment() {
        let content = "KEY=value # inline comment";
        let (vars, _) = parse_content(content);

        assert_eq!(vars.len(), 1);
        assert_eq!(vars[0].value, "value");
        assert_eq!(vars[0].comment, Some("inline comment".to_string()));
    }

    #[test]
    fn test_detect_sensitive_key() {
        let var = EnvVariable::new("API_KEY".to_string(), "abc123".to_string(), 1);
        assert!(var.is_sensitive);

        let var = EnvVariable::new("DATABASE_URL".to_string(), "localhost".to_string(), 1);
        assert!(!var.is_sensitive);
    }

    #[test]
    fn test_detect_sensitive_value() {
        // JWT 형태
        let var = EnvVariable::new("TOKEN".to_string(), "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIn0.signature".to_string(), 1);
        assert!(var.is_sensitive);
    }

    #[test]
    fn test_extract_references() {
        let var = EnvVariable::new(
            "DATABASE_URL".to_string(),
            "postgres://${DB_USER}:${DB_PASS}@localhost".to_string(),
            1
        );

        assert_eq!(var.references.len(), 2);
        assert!(var.references.contains(&"DB_USER".to_string()));
        assert!(var.references.contains(&"DB_PASS".to_string()));
    }

    #[test]
    fn test_compare_env_files() {
        let file1 = EnvFile {
            path: "/.env.dev".to_string(),
            filename: ".env.dev".to_string(),
            directory: "/".to_string(),
            variables: vec![
                EnvVariable::new("KEY1".to_string(), "value1".to_string(), 1),
                EnvVariable::new("KEY2".to_string(), "dev".to_string(), 2),
            ],
            comments: vec![],
            last_modified: String::new(),
            size: 0,
        };

        let file2 = EnvFile {
            path: "/.env.prod".to_string(),
            filename: ".env.prod".to_string(),
            directory: "/".to_string(),
            variables: vec![
                EnvVariable::new("KEY1".to_string(), "value1".to_string(), 1),
                EnvVariable::new("KEY2".to_string(), "prod".to_string(), 2),
                EnvVariable::new("KEY3".to_string(), "new".to_string(), 3),
            ],
            comments: vec![],
            last_modified: String::new(),
            size: 0,
        };

        let comparison = compare_env_files(&file1, &file2);

        assert_eq!(comparison.same.len(), 1);        // KEY1
        assert_eq!(comparison.different.len(), 1);   // KEY2
        assert_eq!(comparison.only_in_first.len(), 0);
        assert_eq!(comparison.only_in_second.len(), 1); // KEY3
    }
}
```

---

## 보안 고려사항

1. **민감 정보 마스킹**: API 키, 시크릿 등 자동 감지 및 마스킹
2. **클립보드 경고**: 민감 정보 복사 시 경고 표시
3. **gitignore 확인**: .env가 gitignore에 없으면 경고
4. **값 노출 최소화**: 기본적으로 민감 정보 숨김
5. **로깅 제외**: 민감 정보는 로그에 기록 안 함

---

## Cargo.toml 추가 의존성

```toml
[dependencies]
# 기존 의존성...
walkdir = "2"  # 디렉토리 재귀 탐색
```

---

## 참고 자료

- [dotenv 형식 명세](https://www.dotenv.org/docs/)
- [12-Factor App - Config](https://12factor.net/config)
- [dotenvy crate](https://docs.rs/dotenvy/)
