# Yuumi Terminal - 개발자를 위한 크로스 플랫폼 터미널

> MobaXterm의 기능성 + Warp의 현대적 UX + Tauri의 경량성

## 개요

### 컨셉
개발자를 위한 **멀티 OS 지원 터미널 프로그램**
- Windows, macOS, Linux 네이티브 지원
- SSH/SFTP 클라이언트 내장
- 현대적인 UX와 경량 설계

### 포지셔닝

```
MobaXterm = "Windows 전용 올인원 터미널" (SSH, SFTP, X11)
Warp = "AI 네이티브 터미널" (macOS/Linux/Windows)
Yuumi = "경량 크로스 플랫폼 터미널" (Tauri 기반, SSH/SFTP 통합)
```

### 시장 분석

| 프로젝트 | 플랫폼 | 특징 | Yuumi와의 관계 |
|----------|--------|------|----------------|
| [Warp](https://www.warp.dev/) | macOS, Linux, Windows | AI 통합, 블록 UI, Rust | UX 참고 |
| [MobaXterm](https://mobaxterm.mobatek.net/) | Windows 전용 | SSH/SFTP/X11 올인원 | 기능 참고 |
| [Windows Terminal](https://github.com/microsoft/terminal) | Windows 전용 | MS 공식, GPU 가속 | 기본 기능 참고 |
| [iTerm2](https://iterm2.com/) | macOS 전용 | 풍부한 기능, Shell Integration | 고급 기능 참고 |
| [Tabby](https://tabby.sh/) | 크로스 플랫폼 | SSH 클라이언트, Electron | 경쟁 (더 경량화) |
| [WezTerm](https://wezterm.com/) | 크로스 플랫폼 | Rust, Lua 설정 | 기술 참고 |
| [Wave](https://www.waveterm.dev/) | 크로스 플랫폼 | 오픈소스, AI 통합 | 아키텍처 참고 |

### 차별점

- **Tauri 기반 경량화**: Electron 대비 10x 작은 바이너리
- **크로스 플랫폼**: Windows, macOS, Linux 네이티브 지원
- **SSH/SFTP 통합**: MobaXterm 수준의 원격 연결 관리
- **현대적 UX**: Command Blocks, Quick Terminal

---

## 핵심 기능

### 1. 터미널 기본

| 기능 | 설명 |
|------|------|
| **멀티 탭** | 탭 생성/닫기/이동/복제, 드래그로 순서 변경 |
| **분할 창** | 수평/수직 분할, 리사이즈, 포커스 이동 |
| **멀티 셸** | CMD, PowerShell, WSL, Git Bash, Bash, Zsh, Fish |
| **GPU 가속 렌더링** | xterm.js + WebGL, 부드러운 스크롤 |
| **유니코드/이모지** | 완전한 유니코드, 24-bit True Color |
| **검색** | 버퍼 내 텍스트 검색, 정규식 지원 |
| **히스토리** | 스크롤백 버퍼, 무제한 히스토리 옵션 |

**사용 시나리오**: 여러 프로젝트를 탭으로 관리하며 동시 작업

---

### 2. SSH/SFTP 클라이언트

| 기능 | 설명 |
|------|------|
| **연결 관리자** | 호스트/포트/사용자/키 저장, 폴더로 그룹화 |
| **인증** | 비밀번호, SSH 키, 에이전트 포워딩 |
| **SFTP 브라우저** | SSH 연결 시 파일 브라우저 자동 표시 |
| **파일 전송** | 드래그앤드롭 업로드/다운로드, 진행률 표시 |
| **점프 호스트** | 다중 홉 SSH (ProxyJump) |
| **포트 포워딩** | 로컬/리모트/다이나믹 포워딩 |

```
예시 - 연결 관리자:
📁 Production
   ├── 🖥️ web-server-1 (user@192.168.1.10)
   ├── 🖥️ web-server-2 (user@192.168.1.11)
   └── 🗄️ db-server (admin@192.168.1.20)
📁 Development
   └── 🖥️ dev-server (dev@10.0.0.5)
```

**사용 시나리오**: 여러 서버에 빠르게 접속하고 파일 전송

---

### 3. 세션 관리

| 기능 | 설명 |
|------|------|
| **프로필** | 셸별 설정 (폰트, 색상, 시작 디렉토리) |
| **세션 저장** | 현재 탭/창 레이아웃 저장 및 복원 |
| **세션 영속성** | 앱 재시작 후 세션 복원 |
| **Quick Connect** | 최근 연결 목록, 즐겨찾기 |

**사용 시나리오**: 매일 같은 작업 환경을 원클릭으로 복원

---

### 4. Command Blocks (Warp 스타일)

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
│ Build completed successfully          │
└───────────────────────────────────────┘
```

| 기능 | 설명 |
|------|------|
| **블록 분리** | 명령어별 출력 분리 |
| **블록 복사** | 블록 단위로 복사/공유 |
| **블록 접기** | 긴 출력 접기/펼치기 |

**사용 시나리오**: 긴 빌드 로그에서 특정 명령어 결과만 확인

---

### 5. Quick Terminal

```
[글로벌 단축키: Ctrl+`]
        ↓
┌─────────────────────────────────────────┐
│ ████████████████████████████████████████│
│                                         │
│  $ _                                    │
│                                         │
└─────────────────────────────────────────┘
        (화면 상단에서 드롭다운)
```

- 글로벌 단축키로 어디서든 터미널 호출
- Quake/Doom 스타일 드롭다운
- 다른 앱 위에 오버레이

**사용 시나리오**: 코드 에디터에서 빠르게 명령어 실행 후 복귀

---

### 6. Snippets (명령어 저장)

| 기능 | 설명 |
|------|------|
| **저장** | 자주 쓰는 명령어 저장 |
| **변수** | `${variable}` 플레이스홀더 |
| **카테고리** | 폴더로 분류 |
| **검색** | 빠른 검색 및 실행 |

```
예시:
📁 Git
   ├── 🔖 커밋 & 푸시: git add -A && git commit -m "${message}" && git push
   └── 🔖 브랜치 정리: git branch --merged | grep -v main | xargs git branch -d
📁 Docker
   └── 🔖 컨테이너 정리: docker system prune -af
📁 Deploy
   └── 🔖 프로덕션 배포: ssh ${server} "cd /app && git pull && pm2 restart all"
```

**사용 시나리오**: 복잡한 배포 명령어를 저장해두고 재사용

---

### 7. 브로드캐스트 입력

```
┌─────────────┬─────────────┬─────────────┐
│ server-1    │ server-2    │ server-3    │
├─────────────┼─────────────┼─────────────┤
│ $ apt update│ $ apt update│ $ apt update│
│ Hit:1 http..│ Hit:1 http..│ Hit:1 http..│
└─────────────┴─────────────┴─────────────┘
        ↑ 동시 입력 (브로드캐스트 모드)
```

- 여러 탭/창에 동시 입력
- 다중 서버 동시 작업

**사용 시나리오**: 여러 서버에 동일한 명령어 동시 실행

---

## 고급 기능 (추후 구현)

| 기능 | 설명 | 우선순위 |
|------|------|----------|
| **시리얼 포트** | COM 포트 연결 (Arduino, 임베디드) | 낮음 |
| **로컬 파일 브라우저** | 사이드 패널 파일 탐색기 | 중 |
| **Git 통합** | 브랜치 상태 바 표시 | 중 |
| **자동화/트리거** | 특정 텍스트 감지 → 액션 실행 | 낮음 |

---

## 기술 스택

| 레이어 | 기술 | 이유 |
|--------|------|------|
| **Framework** | Tauri 2.0 | 경량, 크로스 플랫폼, Rust |
| **Frontend** | React + TypeScript | 생태계, 타입 안정성 |
| **터미널 엔진** | xterm.js + WebGL addon | 검증된 터미널 라이브러리 |
| **Styling** | Tailwind CSS | 빠른 개발, 일관된 디자인 |
| **Backend** | Rust | 시스템 API, 성능 |
| **PTY** | portable-pty / tauri-plugin-pty | PTY 세션 관리 |
| **SSH** | russh | Rust 네이티브 SSH 구현 |
| **SFTP** | russh-sftp | SFTP 프로토콜 |
| **설정 저장** | JSON/TOML | 로컬 파일 |

---

## 프로젝트 구조

```
yuumi/
├── src/                              # Frontend (React)
│   ├── App.tsx
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Sidebar.tsx           # 연결 관리자 사이드바
│   │   │   ├── TabBar.tsx            # 탭 바
│   │   │   └── StatusBar.tsx         # 상태 바
│   │   ├── terminal/
│   │   │   ├── TerminalView.tsx      # xterm.js 래퍼
│   │   │   ├── CommandBlock.tsx      # Command Block 컴포넌트
│   │   │   └── QuickTerminal.tsx     # 드롭다운 터미널
│   │   ├── ssh/
│   │   │   ├── ConnectionManager.tsx # SSH 연결 관리
│   │   │   └── SftpBrowser.tsx       # SFTP 파일 브라우저
│   │   └── common/                   # 공통 컴포넌트
│   ├── pages/
│   │   ├── Terminal/                 # 메인 터미널 뷰
│   │   ├── Settings/                 # 설정 페이지
│   │   └── Snippets/                 # 스니펫 관리
│   ├── hooks/                        # Custom hooks
│   ├── stores/                       # Zustand 상태 관리
│   ├── types/                        # TypeScript 타입
│   └── utils/                        # 유틸리티 함수
├── src-tauri/                        # Backend (Rust)
│   ├── src/
│   │   ├── main.rs
│   │   ├── lib.rs
│   │   ├── commands/
│   │   │   ├── mod.rs
│   │   │   ├── terminal.rs           # PTY/터미널 명령
│   │   │   ├── ssh.rs                # SSH 연결 명령
│   │   │   ├── sftp.rs               # SFTP 명령
│   │   │   ├── session.rs            # 세션 관리
│   │   │   └── snippet.rs            # 스니펫 관리
│   │   ├── services/
│   │   │   ├── pty_service.rs        # PTY 서비스
│   │   │   ├── ssh_service.rs        # SSH 서비스
│   │   │   └── sftp_service.rs       # SFTP 서비스
│   │   └── models/
│   │       ├── connection.rs         # 연결 정보 모델
│   │       └── session.rs            # 세션 모델
│   ├── Cargo.toml
│   └── tauri.conf.json
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── vite.config.ts
```

---

## UI 컨셉

```
┌─────────────────────────────────────────────────────┐
│ [≡] Yuumi Terminal                        [─][□][×] │
├────────┬────────────────────────────────────────────┤
│        │ [Tab1] [Tab2] [Tab3] [+]                   │
│ 연결   ├────────────────────────────────────────────┤
│ 관리자 │ ┌─ Command ────────────────────────────┐   │
│        │ │ $ git status                         │   │
│ ─────  │ ├──────────────────────────────────────┤   │
│ 📁 Prod│ │ On branch main                       │   │
│   └ web│ │ Changes not staged for commit:       │   │
│   └ db │ │   modified: src/app.ts               │   │
│ 📁 Dev │ └──────────────────────────────────────┘   │
│   └ srv│                                            │
│        │ ┌─ Command ────────────────────────────┐   │
│ ─────  │ │ $ npm run build                      │   │
│ 📋     │ ├──────────────────────────────────────┤   │
│ 스니펫 │ │ Build completed successfully         │   │
│        │ └──────────────────────────────────────┘   │
├────────┼────────────────────────────────────────────┤
│ ⚙️     │ user@host:~/project $ _                    │
└────────┴────────────────────────────────────────────┘
```

**레이아웃:**
- 왼쪽: 연결 관리자 + 스니펫 (접을 수 있음)
- 상단: 탭 바
- 중앙: 터미널 영역 (Command Blocks)
- 하단: 입력 라인 + 상태 바

---

## 개발 로드맵

| Phase | 목표 | 상세 |
|-------|------|------|
| **1** | MVP | 멀티 탭, 분할 창, 멀티 셸, 기본 설정 |
| **2** | SSH | SSH 연결 관리자, 인증, 세션 저장 |
| **3** | SFTP | 파일 브라우저, 전송 |
| **4** | UX | Command Blocks, Quick Terminal |
| **5** | Snippets | 명령어 저장, 변수 치환 |
| **6** | 고급 | 브로드캐스트, 자동화 |
| **7** | 배포 | 인스톨러, 자동 업데이트 |

---

## 플랫폼별 고려사항

| 기능 | Windows | Linux | macOS |
|------|---------|-------|-------|
| PTY | ConPTY (Win10 1809+) | pty | pty |
| 기본 셸 | PowerShell, CMD | bash, zsh | zsh, bash |
| SSH 키 경로 | `%USERPROFILE%\.ssh` | `~/.ssh` | `~/.ssh` |
| 글로벌 단축키 | Win+` | Super+` | Cmd+` |

---

## 참고 자료

### UI/UX 참고
- [Warp](https://www.warp.dev/) - Command Blocks, 현대적 UX
- [MobaXterm](https://mobaxterm.mobatek.net/) - SSH/SFTP 통합
- [iTerm2](https://iterm2.com/) - 풍부한 기능

### 기술 참고
- [tauri-terminal](https://github.com/marc2332/tauri-terminal) - Tauri + xterm.js 예제
- [Terminon](https://github.com/Shabari-K-S/terminon) - Tauri 기반 터미널
- [WezTerm](https://github.com/wezterm/wezterm) - Rust 터미널 구현
- [russh](https://github.com/warp-tech/russh) - Rust SSH 라이브러리
