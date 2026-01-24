# Yuumi Terminal - 프로젝트 현황

> 최종 업데이트: 2025-01-24

## 프로젝트 개요

**Yuumi Terminal** - 개발자를 위한 크로스 플랫폼 터미널
- MobaXterm의 기능성 + Warp의 현대적 UX + Tauri의 경량성

## 현재 상태

### 전체 진행률: 15%

```
[███░░░░░░░░░░░░░░░░░] 15%
```

| 단계 | 상태 | 진행률 |
|------|------|--------|
| Phase 0: 기획 & 문서화 | ✅ 완료 | 100% |
| Phase 1: 프로젝트 초기 설정 | ⬜ 시작 안함 | 0% |
| Phase 2: MVP (터미널 코어) | ⬜ 시작 안함 | 0% |
| Phase 3: SSH/SFTP | ⬜ 시작 안함 | 0% |
| Phase 4: UX 기능 | ⬜ 시작 안함 | 0% |
| Phase 5: 고급 기능 | ⬜ 시작 안함 | 0% |
| Phase 6: 배포 | ⬜ 시작 안함 | 0% |

---

## 완료된 작업

### 문서화 (100%)

- [x] 프로젝트 아이디어 재정의 (터미널 중심)
- [x] 시장 분석 및 경쟁사 조사
- [x] 기술 스택 결정
- [x] 핵심 기능 정의 (7개)
- [x] 기능별 상세 스펙 작성
  - [x] 01-terminal-core.md
  - [x] 02-ssh-sftp.md
  - [x] 03-session-management.md
  - [x] 04-command-blocks.md
  - [x] 05-quick-terminal.md
  - [x] 06-snippets.md
  - [x] 07-broadcast-input.md

---

## 핵심 기능 목록

| # | 기능 | 설명 | 우선순위 |
|---|------|------|----------|
| 1 | 터미널 코어 | 멀티 탭, 분할 창, 멀티 셸, GPU 렌더링 | P0 |
| 2 | SSH/SFTP | 연결 관리자, 파일 브라우저, 포트 포워딩 | P0 |
| 3 | 세션 관리 | 프로필, 세션 저장/복원, Quick Connect | P0 |
| 4 | Command Blocks | 명령어별 출력 분리 (Warp 스타일) | P1 |
| 5 | Quick Terminal | 글로벌 단축키 드롭다운 터미널 | P1 |
| 6 | Snippets | 명령어 저장 및 변수 치환 | P1 |
| 7 | 브로드캐스트 입력 | 다중 탭 동시 입력 | P2 |

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| Framework | Tauri 2.0 |
| Frontend | React + TypeScript + Tailwind CSS |
| 터미널 엔진 | xterm.js + WebGL |
| Backend | Rust |
| PTY | portable-pty / tauri-plugin-pty |
| SSH | russh |
| 상태 관리 | Zustand |

---

## 다음 단계

### Phase 1: 프로젝트 초기 설정

1. [ ] Tauri 2.0 + React + TypeScript 프로젝트 생성
2. [ ] Tailwind CSS 설정
3. [ ] 기본 레이아웃 컴포넌트
4. [ ] Zustand 상태 관리 설정
5. [ ] tauri-plugin-pty 연동

### 즉시 실행 가능한 작업

```bash
# 프로젝트 생성
npm create tauri-app@latest yuumi -- --template react-ts

# 의존성 설치
cd yuumi
npm install
npm install -D tailwindcss postcss autoprefixer
npm install zustand xterm xterm-addon-webgl xterm-addon-fit

# Tauri 플러그인
cargo add tauri-plugin-shell tauri-plugin-fs
```

---

## 문서 구조

```
docs/
├── developer-toolkit-idea.md     # 프로젝트 아이디어 (업데이트됨)
├── feature-specs/                # 기능별 상세 스펙
│   ├── 01-terminal-core.md
│   ├── 02-ssh-sftp.md
│   ├── 03-session-management.md
│   ├── 04-command-blocks.md
│   ├── 05-quick-terminal.md
│   ├── 06-snippets.md
│   └── 07-broadcast-input.md
├── progress/                     # 진행 상황
│   ├── PROJECT-STATUS.md         # 현재 문서
│   ├── ROADMAP.md
│   └── BACKLOG.md
├── old/                          # 이전 문서 (아카이브)
│   └── feature-specs/            # 이전 기능 정의
├── api-reference.md              # 업데이트 필요
├── technical-architecture.md     # 업데이트 필요
└── ui-guidelines.md              # 업데이트 필요
```

---

## 의사결정 기록

| 날짜 | 결정 | 이유 |
|------|------|------|
| 2025-01-24 | 프로젝트 방향 전환 | 시스템 유틸리티 → 터미널 프로그램 |
| 2025-01-24 | AI 통합 제외 | Claude Code 등 CLI 도구로 대체 가능 |
| 2025-01-24 | 기존 5개 기능 아카이브 | Port/Hosts/Env/Docker Manager 제외 |
