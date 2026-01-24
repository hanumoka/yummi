# DevToolkit 개발 환경 설정 가이드

> Tauri 2.0 + React + TypeScript 프로젝트 설정

## 필수 도구

### 1. Node.js & npm

**권장 버전:** Node.js 18.x 이상

**Windows:**
```powershell
# winget 사용
winget install OpenJS.NodeJS.LTS

# 또는 https://nodejs.org 에서 다운로드
```

**macOS:**
```bash
# Homebrew 사용
brew install node

# 또는 nvm 사용 (권장)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18
```

**Linux (Ubuntu/Debian):**
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**설치 확인:**
```bash
node --version   # v18.x.x 이상
npm --version    # 9.x.x 이상
```

---

### 2. Rust & Cargo

**모든 플랫폼:**
```bash
# rustup 설치 (Rust 공식 설치 도구)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Windows의 경우 https://rustup.rs 에서 rustup-init.exe 다운로드
```

**설치 후:**
```bash
# 쉘 재시작 또는 환경변수 적용
source $HOME/.cargo/env  # Linux/macOS
# Windows: 새 터미널 열기

# 설치 확인
rustc --version    # 1.70.0 이상
cargo --version    # 1.70.0 이상
```

**Rust 업데이트:**
```bash
rustup update
```

---

### 3. 플랫폼별 추가 의존성

#### Windows

**Visual Studio Build Tools:**
```powershell
# winget 사용
winget install Microsoft.VisualStudio.2022.BuildTools

# 또는 수동 설치
# https://visualstudio.microsoft.com/visual-cpp-build-tools/
# "C++ build tools" 워크로드 선택
```

**WebView2:**
- Windows 10/11에 기본 포함
- 없는 경우: https://developer.microsoft.com/en-us/microsoft-edge/webview2/

#### macOS

**Xcode Command Line Tools:**
```bash
xcode-select --install
```

#### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y \
    libwebkit2gtk-4.1-dev \
    build-essential \
    curl \
    wget \
    file \
    libssl-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev
```

#### Linux (Fedora)

```bash
sudo dnf install -y \
    webkit2gtk4.1-devel \
    openssl-devel \
    curl \
    wget \
    file \
    libappindicator-gtk3-devel \
    librsvg2-devel
```

---

### 4. Tauri CLI

```bash
# cargo로 설치 (권장)
cargo install tauri-cli

# npm으로도 가능 (프로젝트 로컬)
npm install -D @tauri-apps/cli
```

**설치 확인:**
```bash
cargo tauri --version  # tauri-cli 2.x.x
```

---

## IDE 설정 (VS Code 권장)

### 필수 확장

| 확장 | 용도 |
|------|------|
| [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) | Rust 언어 지원 |
| [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) | Tauri 개발 도구 |
| [ES7+ React/Redux/React-Native](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) | React 스니펫 |
| [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) | Tailwind 자동완성 |
| [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | 코드 포맷팅 |
| [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) | 린팅 |

### 권장 확장

| 확장 | 용도 |
|------|------|
| [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) | 인라인 에러 표시 |
| [crates](https://marketplace.visualstudio.com/items?itemName=serayuzgur.crates) | Cargo.toml 버전 관리 |
| [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) | TOML 문법 지원 |
| [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) | Git 통합 |

### VS Code 설정 (settings.json)

```json
{
  // Rust
  "rust-analyzer.checkOnSave.command": "clippy",
  "rust-analyzer.inlayHints.parameterHints.enable": true,

  // TypeScript
  "typescript.preferences.importModuleSpecifier": "relative",

  // Tailwind
  "tailwindCSS.experimental.classRegex": [
    ["cn\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ],

  // 저장 시 포맷
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[rust]": {
    "editor.defaultFormatter": "rust-lang.rust-analyzer"
  },

  // 파일 제외
  "files.exclude": {
    "**/target": true,
    "**/node_modules": true
  }
}
```

---

## 프로젝트 생성

### 1. Tauri 프로젝트 생성

```bash
# create-tauri-app 사용
npm create tauri-app@latest

# 프롬프트 응답:
# ✔ Project name: devtoolkit
# ✔ Choose your package manager: npm
# ✔ Choose your UI template: React
# ✔ Choose your UI flavor: TypeScript
```

### 2. 디렉토리 이동 및 의존성 설치

```bash
cd devtoolkit
npm install
```

### 3. Tailwind CSS 설정

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**tailwind.config.js:**
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**src/index.css:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 4. 추가 의존성 설치

```bash
# 상태 관리
npm install zustand

# 아이콘
npm install lucide-react

# (선택) UI 컴포넌트 라이브러리
npm install daisyui
# 또는
npm install flowbite flowbite-react
```

**daisyUI 설정 (tailwind.config.js):**
```javascript
export default {
  // ...
  plugins: [require("daisyui")],
  daisyui: {
    themes: ["light", "dark"],
  },
}
```

---

## 개발 서버 실행

### Frontend만 실행 (빠른 UI 개발)

```bash
npm run dev
# http://localhost:1420 에서 확인
```

### Tauri 개발 모드 (Full Stack)

```bash
npm run tauri dev
# 또는
cargo tauri dev
```

**첫 실행 시:**
- Rust 의존성 컴파일 (몇 분 소요)
- 이후에는 증분 컴파일로 빠름

### Hot Reload

| 변경 대상 | 동작 |
|----------|------|
| Frontend (React) | 즉시 반영 (HMR) |
| Rust 코드 | 자동 재컴파일 & 앱 재시작 |
| tauri.conf.json | 수동 재시작 필요 |

---

## 빌드 및 패키징

### 개발 빌드

```bash
npm run tauri build -- --debug
```

### 릴리스 빌드

```bash
npm run tauri build
```

### 빌드 결과물 위치

```
src-tauri/target/release/bundle/
├── msi/                    # Windows MSI 인스톨러
├── nsis/                   # Windows NSIS 인스톨러
├── deb/                    # Linux DEB 패키지
├── appimage/               # Linux AppImage
├── macos/                  # macOS .app 번들
└── dmg/                    # macOS DMG 이미지
```

### 특정 플랫폼만 빌드

```bash
# Windows만
npm run tauri build -- --bundles msi,nsis

# Linux만
npm run tauri build -- --bundles deb,appimage

# macOS만
npm run tauri build -- --bundles app,dmg
```

---

## 프로젝트 구조 초기화

프로젝트 생성 후 다음 디렉토리 구조로 정리:

```bash
# Frontend 디렉토리 구조 생성
mkdir -p src/components/layout
mkdir -p src/components/common
mkdir -p src/pages/PortManager
mkdir -p src/pages/HostsManager
mkdir -p src/pages/EnvManager
mkdir -p src/pages/DockerDashboard
mkdir -p src/hooks
mkdir -p src/stores
mkdir -p src/types
mkdir -p src/utils

# Backend 디렉토리 구조 생성
mkdir -p src-tauri/src/commands
mkdir -p src-tauri/src/models
mkdir -p src-tauri/src/services
mkdir -p src-tauri/src/utils
```

---

## 환경 변수

### .env 파일 (Frontend)

```env
# .env.development
VITE_APP_NAME=DevToolkit
VITE_LOG_LEVEL=debug

# .env.production
VITE_APP_NAME=DevToolkit
VITE_LOG_LEVEL=error
```

**사용:**
```typescript
const appName = import.meta.env.VITE_APP_NAME;
```

### Rust 환경 변수

```bash
# 개발 시 로그 레벨 설정
RUST_LOG=debug cargo tauri dev
```

---

## 트러블슈팅

### Windows: WebView2 에러

```
Error: WebView2Error: WebView2 not found
```

**해결:**
1. https://developer.microsoft.com/en-us/microsoft-edge/webview2/
2. "Evergreen Bootstrapper" 다운로드 및 설치

### Linux: webkit2gtk 에러

```
error: could not find webkit2gtk-4.1
```

**해결:**
```bash
# Ubuntu/Debian
sudo apt install libwebkit2gtk-4.1-dev

# Fedora
sudo dnf install webkit2gtk4.1-devel
```

### macOS: Xcode 관련 에러

```
xcrun: error: invalid active developer path
```

**해결:**
```bash
xcode-select --install
```

### Rust 컴파일 느림

**해결:**
```toml
# src-tauri/Cargo.toml
[profile.dev]
incremental = true

[profile.dev.package."*"]
opt-level = 3  # 의존성은 최적화
```

### 포트 충돌

```
Error: Address already in use (os error 98)
```

**해결:**
```bash
# 사용 중인 포트 확인
# Windows
netstat -ano | findstr :1420

# Linux/macOS
lsof -i :1420

# 프로세스 종료 후 재시도
```

---

## 유용한 명령어 모음

```bash
# 프로젝트 생성
npm create tauri-app@latest

# 개발 서버
npm run tauri dev

# 빌드
npm run tauri build

# Rust 포맷팅
cargo fmt --manifest-path src-tauri/Cargo.toml

# Rust 린트
cargo clippy --manifest-path src-tauri/Cargo.toml

# 의존성 업데이트
cargo update --manifest-path src-tauri/Cargo.toml

# Tauri 정보 확인
cargo tauri info

# 아이콘 생성 (1024x1024 PNG 필요)
cargo tauri icon src-tauri/icons/app-icon.png
```

---

## 다음 단계

1. [기술 아키텍처](./technical-architecture.md) 이해
2. [학습 로드맵](./learning-roadmap.md) 따라 학습
3. [Port Manager 스펙](./feature-specs/port-manager.md) 확인 후 구현 시작

---

## 참고 자료

- [Tauri Prerequisites](https://v2.tauri.app/start/prerequisites/)
- [Tauri Create a Project](https://v2.tauri.app/start/create-project/)
- [Vite + React + TypeScript](https://vitejs.dev/guide/)
- [Tailwind CSS Installation](https://tailwindcss.com/docs/installation)
