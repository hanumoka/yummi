# 브로드캐스트 입력 스펙

## 개요

여러 터미널 탭/창에 동시에 같은 입력을 전송하는 기능

---

## 1. 컨셉

### 사용 시나리오

```
[브로드캐스트 모드 활성화]

┌─────────────┬─────────────┬─────────────┐
│ server-1    │ server-2    │ server-3    │
├─────────────┼─────────────┼─────────────┤
│ $ apt update│ $ apt update│ $ apt update│  ← 동시 입력
│ Hit:1 http..│ Hit:1 http..│ Hit:1 http..│
│ Reading pkg.│ Get:1 http..│ Hit:2 http..│  ← 출력은 각자
└─────────────┴─────────────┴─────────────┘
        ↑ 입력 (한 번만 타이핑)
```

**사용 사례:**
- 여러 서버에 동일한 명령어 실행
- 클러스터 관리
- 환경 설정 동기화

---

## 2. 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| BC-01 | 브로드캐스트 토글 | 모드 활성화/비활성화 | P0 |
| BC-02 | 대상 선택 | 브로드캐스트할 탭 선택 | P0 |
| BC-03 | 전체 선택 | 모든 탭에 브로드캐스트 | P0 |
| BC-04 | 그룹 선택 | 태그/그룹으로 선택 | P1 |
| BC-05 | 시각적 표시 | 브로드캐스트 대상 표시 | P0 |
| BC-06 | 일시 중지 | 특정 탭 일시 제외 | P1 |
| BC-07 | 입력 지연 | 입력 간 딜레이 옵션 | P2 |

---

## 3. UI 디자인

### 브로드캐스트 활성화 표시

```
┌──────────────────────────────────────────────────────┐
│ [🔊 브로드캐스트 활성] [server-1] [server-2*] [server-3] [+] │
└──────────────────────────────────────────────────────┘
     ↑ 브로드캐스트 표시    ↑ 대상 탭 (테두리 강조)   ↑ 현재 포커스
```

### 대상 선택 다이얼로그

```
┌─────────────────────────────────────────────────┐
│ 브로드캐스트 대상 선택                     [×]   │
├─────────────────────────────────────────────────┤
│ [전체 선택] [전체 해제]                          │
├─────────────────────────────────────────────────┤
│ ☑ server-1    (user@192.168.1.10)     SSH      │
│ ☑ server-2    (user@192.168.1.11)     SSH      │
│ ☑ server-3    (user@192.168.1.12)     SSH      │
│ ☐ local       PowerShell              Local    │
│ ☐ dev-db      (admin@10.0.0.5)        SSH      │
├─────────────────────────────────────────────────┤
│ 그룹으로 선택:                                   │
│   [Production ▼] [적용]                         │
├─────────────────────────────────────────────────┤
│                           [취소] [적용]          │
└─────────────────────────────────────────────────┘
```

### 분할 창에서의 브로드캐스트

```
┌─────────────────────┬─────────────────────┐
│ 🔊 server-1        │ 🔊 server-2        │
├─────────────────────┼─────────────────────┤
│ $ systemctl status │ $ systemctl status │
│ ● nginx.service    │ ● nginx.service    │
│   Active: running  │   Active: running  │
├─────────────────────┴─────────────────────┤
│ 🔊 server-3                               │
├───────────────────────────────────────────┤
│ $ systemctl status                        │
│ ● nginx.service                           │
│   Active: running                         │
└───────────────────────────────────────────┘
  ↑ 모든 창에 동시 입력
```

### 툴바 브로드캐스트 버튼

```
일반 상태:
[📡] ← 브로드캐스트 시작

활성 상태:
[🔊 3개 탭] ← 브로드캐스트 중 (클릭하면 대상 관리)
```

---

## 4. 동작 방식

### 상태 관리

```typescript
interface BroadcastState {
  enabled: boolean;
  targetTabIds: string[];
  sourceTabId: string;      // 입력을 받는 탭
  pausedTabIds: string[];   // 일시 중지된 탭
}
```

### 입력 흐름

```
사용자 입력
    ↓
소스 터미널 (포커스된 탭)
    ↓
브로드캐스트 매니저
    ↓
┌────┴────┬────┴────┐
↓         ↓         ↓
Tab 1    Tab 2    Tab 3
(PTY 1)  (PTY 2)  (PTY 3)
```

### 코드 흐름

```typescript
// 입력 이벤트 핸들링
function handleTerminalInput(data: string) {
  const { enabled, targetTabIds, sourceTabId } = broadcastState;

  if (enabled && targetTabIds.length > 0) {
    // 모든 대상 탭에 입력 전송
    for (const tabId of targetTabIds) {
      sendToTerminal(tabId, data);
    }
  } else {
    // 현재 탭에만 전송
    sendToTerminal(sourceTabId, data);
  }
}
```

---

## 5. 단축키

| 동작 | Windows/Linux | macOS |
|------|---------------|-------|
| 브로드캐스트 토글 | Ctrl+Shift+B | Cmd+Shift+B |
| 대상 선택 다이얼로그 | Ctrl+Alt+B | Cmd+Opt+B |
| 현재 탭 일시 중지 | Ctrl+Shift+P | Cmd+Shift+P |

---

## 6. 설정

```typescript
interface BroadcastSettings {
  // 기본 동작
  defaultTargets: 'all' | 'ssh-only' | 'none';

  // 입력 옵션
  inputDelay: number;       // ms (각 탭 사이 딜레이)
  confirmDangerousCommands: boolean;  // rm, shutdown 등 확인

  // 시각적 표시
  highlightTargets: boolean;
  showBroadcastIndicator: boolean;
}
```

### 위험 명령어 경고

```typescript
const dangerousPatterns = [
  /^rm\s+-rf/,
  /^shutdown/,
  /^reboot/,
  /^halt/,
  /^init\s+0/,
  /^dd\s+/,
  /^mkfs/,
  /^:\(\)\{.*\}/,  // fork bomb
];

function isDangerousCommand(command: string): boolean {
  return dangerousPatterns.some(pattern => pattern.test(command));
}
```

### 경고 다이얼로그

```
┌─────────────────────────────────────────────────┐
│ ⚠️ 위험한 명령어 감지                            │
├─────────────────────────────────────────────────┤
│ 다음 명령어를 3개 탭에 동시 실행하려고 합니다:   │
│                                                 │
│   rm -rf /var/log/*                             │
│                                                 │
│ 대상:                                           │
│   • server-1 (192.168.1.10)                     │
│   • server-2 (192.168.1.11)                     │
│   • server-3 (192.168.1.12)                     │
│                                                 │
│ ☐ 다시 묻지 않기                                 │
│                                                 │
│                           [취소] [실행]          │
└─────────────────────────────────────────────────┘
```

---

## 7. 탭 그룹핑

### 그룹 정의

```typescript
interface TabGroup {
  id: string;
  name: string;
  color?: string;
  tabIds: string[];
}
```

### 자동 그룹핑 옵션

- SSH 연결의 폴더별
- 호스트 패턴 (예: `prod-*`, `dev-*`)
- 수동 태깅

---

## 8. 고급 기능 (향후)

### 명령어 템플릿

여러 서버에 약간씩 다른 명령어 실행:

```
템플릿: docker logs ${container}

server-1: docker logs web-1
server-2: docker logs web-2
server-3: docker logs web-3
```

### 출력 비교

동시 실행 후 출력 비교:

```
┌───────────────────────────────────────────────────┐
│ 출력 비교                                          │
├─────────────┬─────────────┬─────────────┬─────────┤
│ server-1    │ server-2    │ server-3    │ 상태    │
├─────────────┼─────────────┼─────────────┼─────────┤
│ nginx 1.24  │ nginx 1.24  │ nginx 1.24  │ ✓ 동일  │
│ node 18.19  │ node 18.19  │ node 18.17  │ ✗ 다름  │
└─────────────┴─────────────┴─────────────┴─────────┘
```

---

## Tauri Commands

```rust
#[tauri::command]
fn set_broadcast_state(state: BroadcastState) -> Result<(), String>;

#[tauri::command]
fn get_broadcast_state() -> BroadcastState;

#[tauri::command]
fn broadcast_input(data: Vec<u8>, target_ids: Vec<String>) -> Result<(), String>;

#[tauri::command]
fn get_tab_groups() -> Vec<TabGroup>;

#[tauri::command]
fn save_tab_group(group: TabGroup) -> Result<String, String>;

#[tauri::command]
fn delete_tab_group(id: String) -> Result<(), String>;
```

---

## 9. 구현 고려사항

### 동기화 문제

- 네트워크 지연으로 인한 입력 순서 불일치
- 각 터미널의 응답 속도 차이
- 해결: 입력은 동시, 출력은 독립적으로 처리

### 성능

- 많은 탭에 브로드캐스트 시 UI 버벅임 방지
- 입력 버퍼링 및 배치 처리

### 보안

- SSH 세션만 대상으로 하는 옵션
- 위험 명령어 필터링
- 로컬 터미널 실수 방지
