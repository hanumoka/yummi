# Quick Terminal 스펙

## 개요

글로벌 단축키로 어디서든 호출 가능한 드롭다운 터미널 (Quake/Doom 스타일)

---

## 1. 컨셉

### 작동 방식

```
[글로벌 단축키: Ctrl+`]
        ↓
┌─────────────────────────────────────────┐
│ █████████████████████████████████████████│  ← 화면 상단에서
│                                          │     슬라이드 다운
│  $ _                                     │
│                                          │
│                                          │
└──────────────────────────────────────────┘
        (다른 앱 위에 오버레이)

[단축키 다시 누르면]
        ↑
      슬라이드 업 (숨김)
```

---

## 2. 기능 요구사항

| ID | 기능 | 설명 | 우선순위 |
|----|------|------|----------|
| QT-01 | 글로벌 단축키 | 시스템 전역 단축키 등록 | P0 |
| QT-02 | 드롭다운 애니메이션 | 부드러운 슬라이드 애니메이션 | P0 |
| QT-03 | 오버레이 | 다른 앱 위에 표시 | P0 |
| QT-04 | 포커스 복원 | 닫을 때 이전 앱으로 포커스 복원 | P0 |
| QT-05 | 높이 조절 | 드래그로 높이 조절 | P1 |
| QT-06 | 위치 설정 | 상단/하단/좌측/우측 선택 | P1 |
| QT-07 | 모니터 선택 | 표시할 모니터 설정 | P1 |
| QT-08 | 세션 유지 | Quick Terminal 세션 유지 | P0 |
| QT-09 | 멀티 탭 | Quick Terminal 내 탭 지원 | P2 |

---

## 3. 글로벌 단축키 구현

### Windows

```rust
use windows::Win32::UI::Input::KeyboardAndMouse::*;

// 글로벌 핫키 등록
unsafe {
    RegisterHotKey(
        hwnd,
        HOTKEY_ID,
        MOD_CONTROL | MOD_NOREPEAT,
        VK_OEM_3.0 as u32,  // ` 키
    );
}
```

### macOS

```rust
// Tauri의 global-shortcut 플러그인 사용
// 또는 Accessibility API

use tauri_plugin_global_shortcut::GlobalShortcutExt;

app.global_shortcut().register("Ctrl+`", |_, _| {
    toggle_quick_terminal();
});
```

### Linux

```rust
// X11: XGrabKey
// Wayland: layer-shell 프로토콜 (제한적)

// Tauri global-shortcut 플러그인 사용
```

### Tauri 플러그인

```toml
[dependencies]
tauri-plugin-global-shortcut = "2"
```

```rust
// main.rs
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_global_shortcut::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

---

## 4. 창 동작

### 창 속성

```typescript
interface QuickTerminalWindow {
  // 위치
  position: 'top' | 'bottom' | 'left' | 'right';
  monitor: 'current' | 'primary' | number;

  // 크기
  size: number;  // 높이/너비 (position에 따라)
  sizePercent: number;  // 화면 대비 % (기본: 40%)

  // 동작
  animation: boolean;
  animationDuration: number;  // ms (기본: 200)
  hideOnFocusLoss: boolean;   // 포커스 잃으면 숨김

  // 외관
  opacity: number;  // 0~1 (기본: 1)
}
```

### Tauri 창 설정

```rust
// Quick Terminal 창 생성
fn create_quick_terminal_window(app: &AppHandle) -> Result<Window, Error> {
    let monitor = app.primary_monitor()?.unwrap();
    let size = monitor.size();

    WindowBuilder::new(app, "quick-terminal", WindowUrl::App("quick-terminal.html".into()))
        .title("Quick Terminal")
        .inner_size(size.width as f64, (size.height as f64) * 0.4)
        .position(0.0, 0.0)
        .decorations(false)      // 제목 표시줄 없음
        .always_on_top(true)     // 항상 위
        .skip_taskbar(true)      // 작업 표시줄에 안 보임
        .visible(false)          // 초기에 숨김
        .transparent(true)       // 투명 지원
        .build()
}
```

---

## 5. 애니메이션

### 슬라이드 다운 (표시)

```typescript
async function showQuickTerminal() {
  const window = await getQuickTerminalWindow();
  const monitor = await currentMonitor();

  // 시작 위치 (화면 위)
  await window.setPosition({ x: 0, y: -windowHeight });
  await window.show();

  // 애니메이션
  const duration = 200; // ms
  const fps = 60;
  const frames = duration / (1000 / fps);
  const step = windowHeight / frames;

  for (let i = 0; i <= frames; i++) {
    const y = -windowHeight + (step * i);
    await window.setPosition({ x: 0, y: Math.min(y, 0) });
    await sleep(1000 / fps);
  }

  await window.setFocus();
}
```

### CSS 트랜지션 (대안)

```css
.quick-terminal-container {
  transform: translateY(-100%);
  transition: transform 200ms ease-out;
}

.quick-terminal-container.visible {
  transform: translateY(0);
}
```

---

## 6. UI 디자인

### 기본 레이아웃

```
┌─────────────────────────────────────────────────────┐
│ ▼ Quick Terminal                    [─][□][Pin][×] │  ← 미니 타이틀바
├─────────────────────────────────────────────────────┤
│ [Tab1] [Tab2] [+]                                   │  ← 탭 바 (옵션)
├─────────────────────────────────────────────────────┤
│                                                     │
│  user@host:~/project $ _                            │
│                                                     │
│                                                     │
│                                                     │
├─────────────────────────────────────────────────────┤
│ ═══════════════════════════════════════════════════ │  ← 리사이즈 핸들
└─────────────────────────────────────────────────────┘
```

### 미니 타이틀바 요소

| 요소 | 설명 |
|------|------|
| ▼ | 드래그 핸들 / 위치 표시 |
| Quick Terminal | 제목 |
| [─] | 최소화 (메인 앱으로) |
| [□] | 메인 창에서 열기 |
| [Pin] | 항상 위 토글 |
| [×] | 숨기기 |

### 리사이즈

- 하단 테두리 드래그로 높이 조절
- 최소/최대 높이 제한

---

## 7. 설정

### 설정 UI

```
┌─────────────────────────────────────────────────┐
│ Quick Terminal 설정                             │
├─────────────────────────────────────────────────┤
│ 단축키                                          │
│   글로벌 단축키: [Ctrl+`______] [변경]          │
│                                                 │
│ 위치                                            │
│   ○ 상단  ○ 하단  ○ 좌측  ○ 우측              │
│                                                 │
│ 모니터                                          │
│   ○ 현재 커서 위치  ○ 주 모니터  ○ 모니터 2   │
│                                                 │
│ 크기                                            │
│   높이: [40___]% (화면 대비)                    │
│                                                 │
│ 동작                                            │
│   ☑ 애니메이션 효과                             │
│   ☑ 포커스 잃으면 숨기기                        │
│   ☐ 시작 시 자동 실행                           │
│                                                 │
│ 외관                                            │
│   투명도: [────●────] 100%                      │
│   ☐ 배경 블러 효과                              │
└─────────────────────────────────────────────────┘
```

### 설정 데이터

```typescript
interface QuickTerminalSettings {
  enabled: boolean;
  shortcut: string;           // 글로벌 단축키

  position: 'top' | 'bottom' | 'left' | 'right';
  monitor: 'cursor' | 'primary' | number;
  sizePercent: number;        // 10~90

  animation: boolean;
  animationDuration: number;  // ms
  hideOnFocusLoss: boolean;
  startOnBoot: boolean;       // 시스템 시작 시 실행

  opacity: number;            // 0~1
  blur: boolean;              // 배경 블러

  // 터미널 설정
  profileId?: string;         // 사용할 프로필
  preserveSession: boolean;   // 세션 유지
}
```

---

## 8. 단축키 충돌 처리

### 충돌 감지

```typescript
async function registerGlobalShortcut(shortcut: string): Promise<boolean> {
  try {
    await invoke('register_global_shortcut', { shortcut });
    return true;
  } catch (error) {
    if (error.includes('already registered')) {
      // 다른 앱에서 사용 중
      showNotification('단축키가 다른 앱에서 사용 중입니다.');
      return false;
    }
    throw error;
  }
}
```

### 대체 단축키 제안

- Ctrl+` (기본)
- Ctrl+Shift+`
- Alt+`
- F12
- Ctrl+Space

---

## 9. 트레이 아이콘 연동

### 트레이 메뉴

```
┌─────────────────────────┐
│ Yuumi Terminal          │
├─────────────────────────┤
│ Quick Terminal 열기     │
│ 메인 창 열기            │
├─────────────────────────┤
│ ⚙️ 설정                 │
├─────────────────────────┤
│ 종료                    │
└─────────────────────────┘
```

### 트레이 아이콘 클릭

- 왼쪽 클릭: Quick Terminal 토글
- 오른쪽 클릭: 메뉴

---

## Tauri Commands

```rust
#[tauri::command]
async fn toggle_quick_terminal(app: AppHandle) -> Result<(), String>;

#[tauri::command]
async fn show_quick_terminal(app: AppHandle) -> Result<(), String>;

#[tauri::command]
async fn hide_quick_terminal(app: AppHandle) -> Result<(), String>;

#[tauri::command]
fn get_quick_terminal_settings() -> QuickTerminalSettings;

#[tauri::command]
fn save_quick_terminal_settings(settings: QuickTerminalSettings) -> Result<(), String>;

#[tauri::command]
async fn register_global_shortcut(app: AppHandle, shortcut: String) -> Result<(), String>;

#[tauri::command]
async fn unregister_global_shortcut(app: AppHandle) -> Result<(), String>;
```

---

## 10. 플랫폼별 고려사항

### Windows

- 전역 단축키: RegisterHotKey API
- 항상 위: HWND_TOPMOST
- 작업 표시줄 숨김: WS_EX_TOOLWINDOW

### macOS

- 전역 단축키: Carbon API 또는 Accessibility
- 전체 화면 앱 위에 표시: NSWindow.Level
- Spaces 동작 고려

### Linux (X11)

- 전역 단축키: XGrabKey
- 항상 위: _NET_WM_STATE_ABOVE
- 컴포지터 의존적 효과

### Linux (Wayland)

- 전역 단축키: 제한적 (보안 모델)
- layer-shell 프로토콜 필요
- 일부 기능 미지원 가능
