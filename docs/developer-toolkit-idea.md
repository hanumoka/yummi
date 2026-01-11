# DevToolkit - 시스템 레벨 개발자 도구

> 크로스 플랫폼 시스템 유틸리티 for Developers

## 개요

### 컨셉
DevToys가 커버하지 않는 **시스템 레벨 개발 도구**에 집중한 경량 툴킷

### 포지셔닝

```
DevToys = "데이터 변환 도구" (텍스트, 인코딩, 포맷팅)
DevToolkit = "시스템 레벨 도구" (Port, Hosts, Docker, Env)
```

**경쟁이 아닌 보완 관계**

### 시장 분석

| 프로젝트 | 플랫폼 | 특징 | 우리와의 관계 |
|----------|--------|------|---------------|
| [DevToys 2.0](https://devtoys.app/) | Windows, macOS, Linux | 데이터 변환 도구 30개+ | 보완 (겹치지 않음) |
| [DevUtils](https://devutils.com/) | macOS 전용 (유료) | 올인원 도구 | 경쟁 |
| [DevBox](https://www.dev-box.app/) | 크로스 플랫폼 | Tauri 기반, 기본 변환 도구 | 보완 |
| Docker Desktop | 크로스 플랫폼 | 무겁고 리소스 많이 사용 | 대체 (경량화) |
| SwitchHosts | 크로스 플랫폼 | Hosts 전용, 오래됨 | 대체 |

### 차별점

- DevToys에 없는 **시스템 레벨 기능** 제공
- Docker Desktop보다 **가벼운** 컨테이너 관리
- 하나의 앱에서 **Port + Hosts + Env + Docker** 통합 관리

---

## 핵심 기능 (4개)

### 1. Port Manager
포트 모니터링 및 프로세스 관리

```
기능:
- 사용 중인 포트 목록 확인
- 포트별 프로세스 정보 (PID, 이름, 경로)
- 원클릭 프로세스 종료
- 실시간 모니터링 (자동 새로고침)
- 포트 필터링/검색

기술적 구현:
- Windows: netstat -ano + tasklist
- Linux/macOS: ss / lsof
```

**사용 시나리오**: "3000번 포트 누가 쓰고 있지?" → 바로 확인 & 종료

---

### 2. Hosts Manager
hosts 파일 GUI 관리

```
기능:
- GUI로 hosts 파일 편집
- 프로필별 관리 (개발/스테이징/운영)
- 원클릭 on/off 토글
- 백업/복원
- 변경 이력 관리

예시:
[✅] 127.0.0.1  local.myapp.com
[✅] 127.0.0.1  api.local.com
[❌] 192.168.0.10  staging.myapp.com  (비활성)

기술적 구현:
- Windows: C:\Windows\System32\drivers\etc\hosts
- Linux/macOS: /etc/hosts
- 관리자 권한 필요 (Tauri shell plugin)
```

**사용 시나리오**: 개발/스테이징 환경 전환 시 hosts 원클릭 변경

---

### 3. Env Manager
환경변수 및 .env 파일 관리

```
기능:
- 프로젝트별 .env 프로필 관리
- 환경변수 비교 (dev vs prod)
- 민감정보 마스킹 (API 키, 비밀번호)
- 원클릭 프로필 전환
- 시크릿 제외 내보내기 (.env.example 생성)
- 시스템 환경변수 조회

예시:
📁 my-project/
   ├── 🟢 development (활성)
   ├── 🔵 staging
   └── 🔴 production

기술적 구현:
- dotenv 파싱
- 파일 시스템 접근
- 심볼릭 링크 또는 파일 복사
```

**사용 시나리오**: 로컬 개발 ↔ 스테이징 테스트 환경 빠른 전환

---

### 4. Docker Dashboard
Docker Desktop 경량 대체

```
기능:
- 컨테이너 목록/상태 확인
- 원클릭 시작/정지/재시작
- 로그 실시간 보기 (tail -f)
- 포트 매핑 한눈에 확인
- docker-compose 프로젝트 관리
- 이미지 목록 및 정리

예시:
📦 postgres:15     Running   5432:5432   [Stop] [Logs]
📦 redis:7         Running   6379:6379   [Stop] [Logs]
📦 my-app          Stopped              [Start]

기술적 구현:
- Docker Engine API (REST)
- Unix socket: /var/run/docker.sock
- Windows: named pipe
```

**사용 시나리오**: Docker Desktop 없이 가볍게 컨테이너 관리

---

## 추후 확장 가능 기능

> 핵심 4개 완성 후 선택적으로 추가

| 기능 | 우선순위 | 비고 |
|------|----------|------|
| API 테스터 | 중 | 간단한 REST 호출 |
| Log Viewer | 중 | 여러 로그 파일 모니터링 |
| SSH 터널 관리 | 낮음 | 포트 포워딩 관리 |
| 인증서 관리 | 낮음 | mkcert 래핑 |

---

## 기술 스택

| 영역 | 기술 | 이유 |
|------|------|------|
| **Framework** | Tauri 2.0 | 경량, 크로스 플랫폼, Rust 학습 |
| **Frontend** | React + TypeScript | 생태계, 타입 안정성 |
| **Styling** | Tailwind CSS | 빠른 개발, 일관된 디자인 |
| **Backend** | Rust | 시스템 API 접근, 성능 |
| **Build** | Vite | 빠른 HMR |

---

## 프로젝트 구조

```
devtoolkit/
├── src/                          # Frontend (React)
│   ├── App.tsx
│   ├── components/
│   │   ├── Sidebar.tsx           # 네비게이션
│   │   └── common/               # 공통 컴포넌트
│   ├── pages/
│   │   ├── PortManager/
│   │   │   ├── index.tsx
│   │   │   └── components/
│   │   ├── HostsManager/
│   │   │   ├── index.tsx
│   │   │   └── components/
│   │   ├── EnvManager/
│   │   │   ├── index.tsx
│   │   │   └── components/
│   │   └── DockerDashboard/
│   │       ├── index.tsx
│   │       └── components/
│   ├── hooks/                    # Custom hooks
│   ├── types/                    # TypeScript 타입
│   └── utils/                    # 유틸리티 함수
├── src-tauri/                    # Backend (Rust)
│   ├── src/
│   │   ├── main.rs
│   │   ├── lib.rs
│   │   └── commands/
│   │       ├── mod.rs
│   │       ├── port.rs           # 포트 관련 명령
│   │       ├── hosts.rs          # Hosts 파일 관련
│   │       ├── env.rs            # 환경변수 관련
│   │       └── docker.rs         # Docker API 관련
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
┌─────────────────────────────────────────────────┐
│  DevToolkit                             ─ □ ×  │
├──────────┬──────────────────────────────────────┤
│          │                                      │
│ 🔌 Ports │   Port Manager                       │
│          │   ┌─────────────────────────────┐   │
│ 🌍 Hosts │   │ Port │ PID  │ Process │     │   │
│          │   │ 3000 │ 1234 │ node    │ [X] │   │
│ 🔐 Env   │   │ 8080 │ 5678 │ java    │ [X] │   │
│          │   │ 5432 │ 9012 │ postgres│ [X] │   │
│ 🐳 Docker│   └─────────────────────────────┘   │
│          │                                      │
│          │   [🔄 Refresh]  [🔍 Filter]          │
│──────────│──────────────────────────────────────│
│ ⚙️ 설정  │                                      │
└──────────┴──────────────────────────────────────┘
```

- 왼쪽: 사이드바 네비게이션 (아이콘 + 텍스트)
- 오른쪽: 선택된 도구 컨텐츠 영역
- 하단: 설정 (테마, 언어 등)

---

## 개발 로드맵

| Phase | 내용 | 상세 |
|-------|------|------|
| **1** | 프로젝트 설정 | Tauri + React + TypeScript 초기 설정 |
| **2** | Port Manager | MVP 구현 (목록, 종료, 필터) |
| **3** | Hosts Manager | GUI 편집, 프로필, 토글 |
| **4** | Env Manager | .env 파일 관리, 비교, 전환 |
| **5** | Docker Dashboard | 컨테이너 목록, 제어, 로그 |
| **6** | 마무리 | UI 다듬기, 설정, 배포 |

---

## 기술적 고려사항

### 권한 관리
| 기능 | 필요 권한 | 처리 방법 |
|------|-----------|-----------|
| Port Manager | 일반 | 없음 |
| Hosts Manager | **관리자** | UAC 프롬프트 (Windows), sudo (Linux/macOS) |
| Env Manager | 일반 | 파일 읽기/쓰기 |
| Docker Dashboard | Docker 그룹 | Docker 설치 확인 필요 |

### 플랫폼별 차이
| 기능 | Windows | Linux | macOS |
|------|---------|-------|-------|
| 포트 조회 | netstat | ss, lsof | lsof |
| Hosts 경로 | `C:\Windows\System32\drivers\etc\hosts` | `/etc/hosts` | `/etc/hosts` |
| Docker 소켓 | named pipe | `/var/run/docker.sock` | `/var/run/docker.sock` |

---

## 참고 자료

### UI/UX 참고
- [DevToys](https://devtoys.app/) - 깔끔한 도구 UI
- [Warp Terminal](https://www.warp.dev/) - 현대적인 개발자 도구 UI

### 기술 참고
- [Tauri Documentation](https://v2.tauri.app/)
- [Awesome Tauri](https://github.com/tauri-apps/awesome-tauri)

### 보완 도구 (데이터 변환은 여기서)
- [DevToys](https://devtoys.app/) - Base64, JWT, JSON, Hash 등
