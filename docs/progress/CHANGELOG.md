# Yuumi Terminal - 변경 이력

이 문서는 프로젝트의 주요 변경사항을 기록합니다.

형식: [Keep a Changelog](https://keepachangelog.com/ko/1.0.0/) 기반

---

## [미출시]

### 추가됨 (Added)
- 없음

### 변경됨 (Changed)
- 없음

### 수정됨 (Fixed)
- 없음

### 제거됨 (Removed)
- 없음

---

## [0.0.2] - 2025-01-24

### 변경됨 (Changed)

#### 프로젝트 방향 전환
- **DevToolkit에서 Yuumi Terminal로 전환**
  - 시스템 유틸리티 도구 → 개발자용 터미널 프로그램
  - 참고 프로젝트: Warp, MobaXterm, Tabby 등

#### 기능 재정의
- 기존 5개 기능 아카이브 (Port/Hosts/Env/Docker Manager, Terminal Manager)
- 새로운 7개 핵심 기능 정의:
  1. 터미널 코어 (멀티 탭, 분할 창, GPU 렌더링)
  2. SSH/SFTP 클라이언트
  3. 세션 관리
  4. Command Blocks (Warp 스타일)
  5. Quick Terminal (드롭다운)
  6. Snippets (명령어 저장)
  7. 브로드캐스트 입력

#### 문서 업데이트
- `developer-toolkit-idea.md` - 터미널 중심으로 재작성
- `api-reference.md` - 새로운 터미널 API 정의
- `technical-architecture.md` - 터미널 아키텍처 재작성
- 7개 기능별 상세 스펙 작성 (`docs/feature-specs/`)
- 로드맵 및 백로그 업데이트

### 추가됨 (Added)

#### 기능 명세서 (신규)
- `01-terminal-core.md` - 터미널 코어 스펙
- `02-ssh-sftp.md` - SSH/SFTP 클라이언트 스펙
- `03-session-management.md` - 세션 관리 스펙
- `04-command-blocks.md` - Command Blocks 스펙
- `05-quick-terminal.md` - Quick Terminal 스펙
- `06-snippets.md` - Snippets 스펙
- `07-broadcast-input.md` - 브로드캐스트 입력 스펙

### 제거됨 (Removed)

#### 기능 명세서 (아카이브됨 → `docs/old/`)
- `port-manager.md`
- `hosts-manager.md`
- `env-manager.md`
- `docker-dashboard.md`
- `terminal-manager.md`

### 의사결정 기록
| 결정 | 이유 |
|------|------|
| 프로젝트 방향 전환 | 시스템 유틸리티보다 터미널 프로그램이 더 유용 |
| AI 통합 제외 | Claude Code 등 CLI 도구로 대체 가능 |
| 기존 기능 아카이브 | 새 방향과 맞지 않음 |

---

## [0.0.1] - 2025-01-11

### 추가됨 (Added)

#### 문서화
- 프로젝트 아이디어 문서 (`developer-toolkit-idea.md`)
- 기술 아키텍처 설계 (`technical-architecture.md`)
- API 레퍼런스 (`api-reference.md`)
- 개발 환경 설정 가이드 (`development-setup.md`)
- Rust 크레이트 가이드 (`rust-crates.md`)
- UI 가이드라인 (`ui-guidelines.md`)
- 테스트 전략 (`testing-strategy.md`)
- 학습 로드맵 (`learning-roadmap.md`)
- 학습 분석 (`learning-analysis.md`)

#### 기능 명세서 (v1 - 아카이브됨)
- Port Manager 스펙
- Hosts Manager 스펙
- Env Manager 스펙
- Docker Dashboard 스펙
- Terminal Manager 스펙

#### 진행상황 관리
- 진행상황 관리 시스템 구축 (`docs/progress/`)
- README.md - 사용 가이드
- PROJECT-STATUS.md - 현황 대시보드
- ROADMAP.md - 마일스톤 로드맵
- CHANGELOG.md - 변경 이력
- BACKLOG.md - 백로그
- 스프린트 템플릿

---

## 버전 관리 규칙

### 버전 번호 형식
`MAJOR.MINOR.PATCH`

- **MAJOR**: 호환되지 않는 변경
- **MINOR**: 새 기능 추가 (호환 유지)
- **PATCH**: 버그 수정

### 예정 버전
- `0.1.0`: 프로젝트 초기 설정 완료
- `0.2.0`: 터미널 코어 MVP
- `0.3.0`: SSH/SFTP 클라이언트
- `0.4.0`: UX 기능 (Command Blocks, Quick Terminal, Snippets)
- `0.5.0`: 고급 기능 (브로드캐스트, 테마 시스템)
- `1.0.0`: 첫 정식 릴리즈

---

## 변경 유형 정의

| 유형 | 설명 |
|------|------|
| **Added** | 새로운 기능 추가 |
| **Changed** | 기존 기능 변경 |
| **Deprecated** | 곧 제거될 기능 |
| **Removed** | 제거된 기능 |
| **Fixed** | 버그 수정 |
| **Security** | 보안 취약점 수정 |

---

*이 파일은 주요 변경사항 발생 시 업데이트됩니다.*
