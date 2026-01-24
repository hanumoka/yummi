# Snippets (명령어 저장) 스펙

## 개요

자주 사용하는 명령어를 저장하고 빠르게 실행하는 기능

---

## 1. 컨셉

### 사용 예시

```
저장된 스니펫:
┌─────────────────────────────────────────────────┐
│ 📁 Git                                          │
│   ├── 🔖 커밋 & 푸시                            │
│   │   git add -A && git commit -m "${msg}" && git push
│   └── 🔖 브랜치 정리                            │
│       git branch --merged | grep -v main | xargs git branch -d
│ 📁 Docker                                       │
│   └── 🔖 컨테이너 정리                          │
│       docker system prune -af                   │
│ 📁 Deploy                                       │
│   └── 🔖 프로덕션 배포                          │
│       ssh ${server} "cd /app && git pull && pm2 restart all"
└─────────────────────────────────────────────────┘

실행 시:
┌─────────────────────────────────────────────────┐
│ 프로덕션 배포                                   │
├─────────────────────────────────────────────────┤
│ 변수 입력:                                      │
│   server: [prod-server-1_____]                  │
│                                                 │
│ 미리보기:                                       │
│   ssh prod-server-1 "cd /app && git pull && pm2 restart all"
│                                                 │
│                          [취소] [실행]          │
└─────────────────────────────────────────────────┘
```

---

## 2. 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| SNP-01 | 스니펫 생성 | 새 스니펫 생성 | P0 |
| SNP-02 | 스니펫 편집 | 기존 스니펫 수정 | P0 |
| SNP-03 | 스니펫 삭제 | 스니펫 삭제 | P0 |
| SNP-04 | 폴더 관리 | 폴더로 분류 | P0 |
| SNP-05 | 변수 지원 | `${var}` 플레이스홀더 | P0 |
| SNP-06 | 빠른 실행 | 단축키로 실행 | P0 |
| SNP-07 | 검색 | 스니펫 검색 | P0 |
| SNP-08 | 가져오기/내보내기 | JSON 형식 | P1 |
| SNP-09 | 히스토리 기반 제안 | 자주 쓰는 명령어 제안 | P2 |
| SNP-10 | 명령어에서 생성 | Command Block에서 스니펫 생성 | P1 |

---

## 3. 데이터 모델

```typescript
interface Snippet {
  id: string;
  name: string;
  description?: string;
  command: string;
  folderId?: string;

  // 변수
  variables: SnippetVariable[];

  // 메타
  tags?: string[];
  shortcut?: string;      // 개별 단축키
  runCount: number;       // 실행 횟수
  lastRunAt?: Date;
  createdAt: Date;
  updatedAt: Date;
}

interface SnippetVariable {
  name: string;           // 변수 이름
  description?: string;   // 설명
  defaultValue?: string;  // 기본값
  type: 'text' | 'select' | 'password';
  options?: string[];     // type이 'select'일 때
}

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

## 4. 변수 시스템

### 변수 문법

```bash
# 기본 변수
${variable}

# 기본값 포함
${variable:default_value}

# 설명 포함 (UI 표시용, 주석으로)
${variable}  # 서버 주소

# 예시
git commit -m "${message:feat: add new feature}"
ssh ${user:admin}@${host} "${command}"
```

### 내장 변수

| 변수 | 설명 | 예시 |
|------|------|------|
| `${cwd}` | 현재 작업 디렉토리 | /home/user/project |
| `${user}` | 현재 사용자 | user |
| `${host}` | 호스트명 | my-laptop |
| `${date}` | 오늘 날짜 | 2024-01-21 |
| `${time}` | 현재 시간 | 14:30:00 |
| `${timestamp}` | Unix 타임스탬프 | 1705825800 |
| `${clipboard}` | 클립보드 내용 | (클립보드 텍스트) |

### 변수 타입

**text (기본)**
```typescript
{
  name: "message",
  type: "text",
  defaultValue: "feat: "
}
```

**select (선택)**
```typescript
{
  name: "env",
  type: "select",
  options: ["development", "staging", "production"],
  defaultValue: "development"
}
```

**password (마스킹)**
```typescript
{
  name: "token",
  type: "password"
}
```

---

## 5. UI 디자인

### 사이드바 스니펫 패널

```
┌─────────────────────────────────┐
│ 스니펫                    [+] [≡]│
├─────────────────────────────────┤
│ 🔍 검색...                      │
├─────────────────────────────────┤
│ 📁 Git                     [▼]  │
│   ├── 🔖 커밋 & 푸시            │
│   ├── 🔖 브랜치 정리            │
│   └── 🔖 스태시                 │
│ 📁 Docker                  [▼]  │
│   └── 🔖 컨테이너 정리          │
│ 📁 Deploy                  [▼]  │
│   ├── 🔖 프로덕션 배포          │
│   └── 🔖 스테이징 배포          │
├─────────────────────────────────┤
│ 최근 사용                       │
│   🕐 커밋 & 푸시 (5분 전)       │
│   🕐 컨테이너 정리 (1시간 전)   │
└─────────────────────────────────┘
```

### 스니펫 생성/편집 다이얼로그

```
┌─────────────────────────────────────────────────┐
│ 스니펫 편집                               [×]   │
├─────────────────────────────────────────────────┤
│ 이름:                                           │
│ [커밋 & 푸시_______________________________]   │
│                                                 │
│ 설명 (선택):                                    │
│ [모든 변경사항 커밋 후 푸시__________________]   │
│                                                 │
│ 폴더:                                           │
│ [📁 Git                              ▼]        │
│                                                 │
│ 명령어:                                         │
│ ┌─────────────────────────────────────────────┐│
│ │git add -A && git commit -m "${message}" && g││
│ │it push                                      ││
│ └─────────────────────────────────────────────┘│
│                                                 │
│ 변수:                                           │
│ ┌─────────────────────────────────────────────┐│
│ │ message                                     ││
│ │   타입: [텍스트 ▼]                          ││
│ │   기본값: [feat: ________________]          ││
│ │   설명: [커밋 메시지______________]          ││
│ └─────────────────────────────────────────────┘│
│ [+ 변수 추가]                                   │
│                                                 │
│ 태그:                                           │
│ [git] [commit] [+]                              │
│                                                 │
│ 단축키 (선택):                                  │
│ [Ctrl+Shift+G___]                              │
│                                                 │
│                           [취소] [저장]         │
└─────────────────────────────────────────────────┘
```

### 스니펫 실행 다이얼로그

```
┌─────────────────────────────────────────────────┐
│ 스니펫 실행: 커밋 & 푸시                  [×]   │
├─────────────────────────────────────────────────┤
│ 변수 입력:                                      │
│                                                 │
│ message (커밋 메시지):                          │
│ [feat: add user authentication___________]     │
│                                                 │
│ ───────────────────────────────────────────── │
│ 미리보기:                                       │
│ ┌─────────────────────────────────────────────┐│
│ │git add -A && git commit -m "feat: add user ││
│ │authentication" && git push                  ││
│ └─────────────────────────────────────────────┘│
│                                                 │
│ ☐ 실행 전 편집                                  │
│                                                 │
│                     [취소] [복사] [실행]        │
└─────────────────────────────────────────────────┘
```

### 빠른 실행 팔레트

```
[Ctrl+Shift+P]
┌─────────────────────────────────────────────────┐
│ 🔍 스니펫 검색...                               │
├─────────────────────────────────────────────────┤
│ 🔖 커밋 & 푸시                      Git         │
│ 🔖 브랜치 정리                      Git         │
│ 🔖 컨테이너 정리                    Docker      │
│ 🔖 프로덕션 배포                    Deploy      │
└─────────────────────────────────────────────────┘
```

---

## 6. 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 스니펫 팔레트 열기 | Ctrl+Shift+P | Cmd+Shift+P |
| 스니펫 패널 토글 | Ctrl+Shift+S | Cmd+Shift+S |
| 새 스니펫 | Ctrl+Alt+N | Cmd+Opt+N |
| 선택 영역을 스니펫으로 | Ctrl+Alt+S | Cmd+Opt+S |

---

## 7. 명령어에서 스니펫 생성

### Command Block 컨텍스트 메뉴

```
┌─ Command ─────────────────────────────┐
│ $ docker system prune -af            │  [우클릭]
├───────────────────────────────────────┤     ↓
│ Deleted Containers: 5                 │ ┌─────────────────┐
│ Deleted Images: 12                    │ │ 📋 복사         │
│ Total reclaimed space: 2.3GB          │ │ 🔖 스니펫으로   │  ← 클릭
└───────────────────────────────────────┘ │ 🔁 재실행       │
                                          └─────────────────┘
```

### 히스토리에서 제안

```
┌─────────────────────────────────────────────────┐
│ 💡 자주 사용하는 명령어                          │
├─────────────────────────────────────────────────┤
│ docker-compose up -d         (15회 실행)        │
│ npm run dev                  (42회 실행)        │
│ git pull origin main         (28회 실행)        │
│                                                 │
│                    [스니펫으로 저장]             │
└─────────────────────────────────────────────────┘
```

---

## 8. 가져오기/내보내기

### 내보내기 형식 (JSON)

```json
{
  "version": "1.0",
  "exportedAt": "2024-01-21T12:00:00Z",
  "folders": [
    {
      "id": "folder-1",
      "name": "Git",
      "icon": "git"
    }
  ],
  "snippets": [
    {
      "id": "snippet-1",
      "name": "커밋 & 푸시",
      "command": "git add -A && git commit -m \"${message}\" && git push",
      "folderId": "folder-1",
      "variables": [
        {
          "name": "message",
          "type": "text",
          "defaultValue": "feat: "
        }
      ]
    }
  ]
}
```

### 공유 형식 (단일 스니펫)

```json
{
  "name": "커밋 & 푸시",
  "command": "git add -A && git commit -m \"${message}\" && git push",
  "variables": [...]
}
```

---

## Tauri Commands

```rust
#[tauri::command]
fn get_snippets() -> Vec<Snippet>;

#[tauri::command]
fn get_snippet_folders() -> Vec<SnippetFolder>;

#[tauri::command]
fn save_snippet(snippet: Snippet) -> Result<String, String>;

#[tauri::command]
fn delete_snippet(id: String) -> Result<(), String>;

#[tauri::command]
fn save_snippet_folder(folder: SnippetFolder) -> Result<String, String>;

#[tauri::command]
fn delete_snippet_folder(id: String) -> Result<(), String>;

#[tauri::command]
fn export_snippets(ids: Vec<String>) -> Result<String, String>;  // JSON 반환

#[tauri::command]
fn import_snippets(json: String) -> Result<Vec<String>, String>;  // 가져온 ID 목록

#[tauri::command]
fn get_frequent_commands(limit: usize) -> Vec<FrequentCommand>;

#[tauri::command]
fn increment_snippet_run_count(id: String) -> Result<(), String>;
```

---

## 9. 저장 위치

| 플랫폼 | 경로 |
|--------|------|
| Windows | `%APPDATA%\yuumi\snippets.json` |
| macOS | `~/Library/Application Support/yuumi/snippets.json` |
| Linux | `~/.config/yuumi/snippets.json` |
