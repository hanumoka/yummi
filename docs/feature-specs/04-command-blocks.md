# Command Blocks 스펙

## 개요

Warp 스타일의 명령어별 출력 분리 UI 기능 정의

---

## 1. 컨셉

### 기존 터미널 vs Command Blocks

**기존 터미널:**
```
$ git status
On branch main
Changes not staged for commit:
  modified: src/app.ts
$ npm run build
> project@1.0.0 build
> tsc && vite build
Build completed successfully
$ _
```

**Command Blocks:**
```
┌─ Command ─────────────────────────────┐
│ $ git status                          │
├───────────────────────────────────────┤
│ On branch main                        │
│ Changes not staged for commit:        │
│   modified: src/app.ts                │
└───────────────────────────────────────┘

┌─ Command ─────────────────────────────┐
│ $ npm run build                       │
├───────────────────────────────────────┤
│ > project@1.0.0 build                 │
│ > tsc && vite build                   │
│ Build completed successfully          │
└───────────────────────────────────────┘

$ _   ← 현재 입력 라인
```

---

## 2. 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| CB-01 | 명령어 감지 | 셸 프롬프트에서 명령어 시작 감지 | P0 |
| CB-02 | 블록 생성 | 명령어 실행 시 새 블록 생성 | P0 |
| CB-03 | 출력 캡처 | 명령어 출력을 블록에 표시 | P0 |
| CB-04 | 블록 분리 | 명령어별 시각적 분리 | P0 |
| CB-05 | 블록 복사 | 블록 전체 또는 출력만 복사 | P0 |
| CB-06 | 블록 접기 | 긴 출력 접기/펼치기 | P1 |
| CB-07 | 블록 삭제 | 특정 블록 삭제 | P2 |
| CB-08 | 블록 검색 | 블록 내 텍스트 검색 | P1 |
| CB-09 | 블록 북마크 | 중요 블록 북마크 | P2 |
| CB-10 | 전통 모드 | 일반 터미널 모드 전환 | P1 |

---

## 3. 프롬프트 감지

### Shell Integration

Command Blocks를 구현하려면 셸과의 통합이 필요합니다.

#### Bash/Zsh

```bash
# .bashrc 또는 .zshrc에 추가
__yuumi_preexec() {
  printf '\e]133;C\e\\'  # 명령어 시작
}

__yuumi_precmd() {
  printf '\e]133;D;%s\e\\' "$?"  # 명령어 종료 (exit code)
  printf '\e]133;A\e\\'  # 프롬프트 시작
}

# Bash
trap '__yuumi_preexec' DEBUG
PROMPT_COMMAND='__yuumi_precmd'

# Zsh
preexec_functions+=(__yuumi_preexec)
precmd_functions+=(__yuumi_precmd)
```

#### PowerShell

```powershell
# $PROFILE에 추가
function prompt {
  $exitCode = $LASTEXITCODE
  Write-Host "`e]133;D;$exitCode`e\" -NoNewline
  Write-Host "`e]133;A`e\" -NoNewline
  "PS $($executionContext.SessionState.Path.CurrentLocation)$('>' * ($nestedPromptLevel + 1)) "
}

# PreCommandHandler (PowerShell 7.4+)
$PSReadLineOption = @{
    PreCommandHandler = {
        Write-Host "`e]133;C`e\" -NoNewline
    }
}
Set-PSReadLineOption @PSReadLineOption
```

### OSC 133 시퀀스

| 시퀀스 | 의미 |
|--------|------|
| `\e]133;A\e\\` | 프롬프트 시작 |
| `\e]133;B\e\\` | 프롬프트 종료 (사용자 입력 시작) |
| `\e]133;C\e\\` | 명령어 실행 시작 |
| `\e]133;D;{exit_code}\e\\` | 명령어 실행 종료 |

---

## 4. 블록 데이터 구조

```typescript
interface CommandBlock {
  id: string;

  // 명령어 정보
  command: string;
  cwd: string;
  startTime: Date;
  endTime?: Date;
  exitCode?: number;

  // 출력
  output: string;
  outputLines: number;

  // 상태
  status: 'running' | 'success' | 'error';
  isCollapsed: boolean;
  isBookmarked: boolean;
}
```

---

## 5. UI 디자인

### 블록 구조

```
┌─────────────────────────────────────────────────┐
│ [>] $ git status                    📋 ⋮  12:34 │  ← 헤더
├─────────────────────────────────────────────────┤
│ On branch main                                  │  ← 출력
│ Changes not staged for commit:                  │
│   modified: src/app.ts                          │
│                                                 │
└───────────────────────────────────── ✓ 0.2s ───┘  ← 푸터
```

### 헤더 요소

| 요소 | 설명 |
|------|------|
| [>] | 접기/펼치기 토글 |
| $ | 프롬프트 |
| 명령어 | 실행된 명령어 |
| 📋 | 복사 버튼 |
| ⋮ | 더 보기 메뉴 |
| 시간 | 실행 시간 |

### 푸터 요소

| 요소 | 설명 |
|------|------|
| ✓ / ✗ | 성공/실패 아이콘 |
| 소요 시간 | 명령어 실행 시간 |

### 접힌 상태

```
┌─────────────────────────────────────────────────┐
│ [▶] $ npm run build              📋 ⋮  12:34   │
│     ✓ Build completed (42 lines)     3.2s      │
└─────────────────────────────────────────────────┘
```

### 실행 중 상태

```
┌─────────────────────────────────────────────────┐
│ [◼] $ npm run build                   🔄 12:34 │
├─────────────────────────────────────────────────┤
│ > project@1.0.0 build                           │
│ > tsc && vite build                             │
│ ▊                                               │  ← 커서
└─────────────────────────────────────────────────┘
```

### 에러 상태

```
┌─────────────────────────────────────────────────┐
│ [>] $ npm run test                  📋 ⋮  12:34 │
├─────────────────────────────────────────────────┤
│ FAIL  src/app.test.ts                           │
│   ✗ should work (12ms)                          │
│     Expected: true                              │
│     Received: false                             │
└───────────────────────────────────── ✗ 2.1s ───┘
          (빨간색 테두리)
```

---

## 6. 더 보기 메뉴

```
┌─────────────────────┐
│ 📋 명령어 복사      │
│ 📄 출력 복사        │
│ 📋 전체 복사        │
│ ───────────────────│
│ 🔖 북마크 추가      │
│ 📌 고정            │
│ ───────────────────│
│ 🔁 재실행          │
│ ✏️ 편집 후 실행     │
│ ───────────────────│
│ 🗑️ 삭제            │
└─────────────────────┘
```

---

## 7. 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 블록 접기/펼치기 | Ctrl+. | Cmd+. |
| 모든 블록 접기 | Ctrl+Shift+. | Cmd+Shift+. |
| 이전 블록 | Ctrl+Up | Cmd+Up |
| 다음 블록 | Ctrl+Down | Cmd+Down |
| 블록 출력 복사 | Ctrl+Shift+C | Cmd+Shift+C |
| 블록 모드 전환 | Ctrl+B | Cmd+B |

---

## 8. 설정

```typescript
interface CommandBlockSettings {
  enabled: boolean;           // Command Blocks 활성화
  autoCollapse: boolean;      // 긴 출력 자동 접기
  collapseThreshold: number;  // 자동 접기 라인 수 (기본: 50)
  showTimestamp: boolean;     // 시간 표시
  showDuration: boolean;      // 소요 시간 표시
  showExitCode: boolean;      // 종료 코드 표시
}
```

---

## 9. 구현 고려사항

### Shell Integration 없이 동작

Shell Integration이 설정되지 않은 경우:
1. 기본 프롬프트 패턴 감지 (PS1 분석)
2. Enter 키 감지로 명령어 시작 추정
3. 다음 프롬프트 출력으로 명령어 종료 추정

### 대화형 프로그램

vim, htop 등 대화형 프로그램 실행 시:
- Block 모드 자동 비활성화
- 일반 터미널 모드로 전환
- 프로그램 종료 후 Block 모드 복귀

### 성능

- 긴 출력은 가상 스크롤 적용
- 접힌 블록은 렌더링 최소화
- 오래된 블록은 메모리에서 해제 (스크롤백 설정에 따라)

---

## 10. React 컴포넌트 구조

```typescript
// CommandBlock.tsx
interface CommandBlockProps {
  block: CommandBlock;
  onCopy: (type: 'command' | 'output' | 'all') => void;
  onToggle: () => void;
  onRerun: () => void;
  onDelete: () => void;
}

// BlockContainer.tsx
interface BlockContainerProps {
  blocks: CommandBlock[];
  activeBlockId?: string;
}

// Terminal.tsx
interface TerminalProps {
  mode: 'block' | 'classic';
  // ...
}
```

---

## Tauri Events

```rust
// 명령어 시작 이벤트
#[derive(Clone, Serialize)]
struct CommandStartEvent {
    pty_id: String,
    command: String,
    cwd: String,
    timestamp: DateTime<Utc>,
}

// 명령어 종료 이벤트
#[derive(Clone, Serialize)]
struct CommandEndEvent {
    pty_id: String,
    exit_code: i32,
    duration_ms: u64,
}

// Shell Integration 감지
// OSC 133 시퀀스 파싱하여 이벤트 발생
```
