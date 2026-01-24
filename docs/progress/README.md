# 진행상황 관리 시스템

이 폴더는 **Yuumi Terminal** 프로젝트의 진행상황을 체계적으로 관리하기 위한 문서들을 포함합니다.

## 프로젝트 개요

**Yuumi Terminal** - 개발자를 위한 크로스 플랫폼 터미널
- MobaXterm의 기능성 + Warp의 현대적 UX + Tauri의 경량성
- 기술 스택: Tauri 2.0, React, TypeScript, xterm.js, Rust

## 문서 구조

```
progress/
├── README.md              # 현재 문서 - 사용 가이드
├── PROJECT-STATUS.md      # 프로젝트 현재 상태 대시보드
├── ROADMAP.md             # 마일스톤 및 단계별 로드맵
├── CHANGELOG.md           # 변경 이력
├── BACKLOG.md             # 백로그 및 할 일 목록
└── sprints/               # 스프린트별 상세 기록
    └── SPRINT-TEMPLATE.md # 스프린트 문서 템플릿
```

## 문서별 역할

| 문서 | 역할 | 업데이트 주기 |
|------|------|---------------|
| **PROJECT-STATUS.md** | 현재 전체 상태 한눈에 보기 | 매일 / 작업 완료시 |
| **ROADMAP.md** | 장기 계획, 마일스톤, 단계 | 주간 / 마일스톤 변경시 |
| **CHANGELOG.md** | 주요 변경사항 기록 | 기능 완료시 |
| **BACKLOG.md** | 할 일 목록, 우선순위 관리 | 수시 |
| **sprints/** | 스프린트 단위 상세 기록 | 스프린트 진행중 |

## 핵심 기능 (7개)

| # | 기능 | 설명 | 우선순위 |
|---|------|------|----------|
| 1 | 터미널 코어 | 멀티 탭, 분할 창, GPU 렌더링 | P0 |
| 2 | SSH/SFTP | 연결 관리자, 파일 브라우저 | P0 |
| 3 | 세션 관리 | 프로필, 저장/복원 | P0 |
| 4 | Command Blocks | Warp 스타일 출력 분리 | P1 |
| 5 | Quick Terminal | 드롭다운 터미널 | P1 |
| 6 | Snippets | 명령어 저장/실행 | P1 |
| 7 | 브로드캐스트 입력 | 다중 탭 동시 입력 | P2 |

## 사용 방법

### 1. 일일 작업 시작시
1. `PROJECT-STATUS.md`에서 현재 상태 확인
2. `BACKLOG.md`에서 오늘 할 작업 선택
3. 진행중인 스프린트 문서 업데이트

### 2. 작업 완료시
1. `PROJECT-STATUS.md`의 진행률 업데이트
2. `BACKLOG.md`에서 완료 항목 체크
3. 주요 기능이면 `CHANGELOG.md`에 기록

### 3. 스프린트 시작시
1. `sprints/` 폴더에 새 스프린트 문서 생성
2. `SPRINT-TEMPLATE.md`를 복사하여 사용
3. 스프린트 목표와 할 일 정의

### 4. 마일스톤 완료시
1. `ROADMAP.md`에서 마일스톤 완료 표시
2. `CHANGELOG.md`에 마일스톤 요약 기록
3. `PROJECT-STATUS.md` 전체 업데이트

## 상태 표시 규칙

### 진행 상태 아이콘
- ⬜ 시작 안함 (Not Started)
- 🔄 진행중 (In Progress)
- ✅ 완료 (Completed)
- ⏸️ 보류 (On Hold)
- ❌ 취소 (Cancelled)

### 우선순위 표시
- 🔴 긴급 (Critical)
- 🟠 높음 (High)
- 🟡 보통 (Medium)
- 🟢 낮음 (Low)

### 난이도 표시
- ⭐ 쉬움 (Easy)
- ⭐⭐ 보통 (Medium)
- ⭐⭐⭐ 어려움 (Hard)
- ⭐⭐⭐⭐ 매우 어려움 (Very Hard)

## 버전 관리

이 진행상황 문서들은 Git으로 함께 관리됩니다.
- 주요 마일스톤 완료시 커밋
- 스프린트 완료시 커밋
- 일일 진행상황은 선택적 커밋

---

*마지막 업데이트: 2025-01-24*
