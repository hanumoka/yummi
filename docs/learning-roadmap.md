# DevToolkit 개발을 위한 학습 로드맵

> Tauri + Rust + React + TypeScript 학습 계획

## 개요

| 항목 | 내용 |
|------|------|
| **목표** | DevToolkit 개발에 필요한 기술 역량 확보 |
| **총 학습 기간** | 8~10주 |
| **주당 학습 시간** | 10~15시간 권장 |
| **선수 지식** | Java (보유), React 기초 (보유) |

---

## 학습 단계 Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Phase 1: TypeScript 심화 (1~2주)                               │
│  └─ Java 개발자를 위한 TS, React + TS 프로젝트                   │
├─────────────────────────────────────────────────────────────────┤
│  Phase 2: Rust 기초 (3~4주)                                     │
│  └─ 문법, 소유권, 에러 처리, 모듈 시스템                          │
├─────────────────────────────────────────────────────────────────┤
│  Phase 3: Tauri 기초 (2주)                                      │
│  └─ 프로젝트 구조, Frontend-Backend 연동                         │
├─────────────────────────────────────────────────────────────────┤
│  Phase 4: 실전 프로젝트 (2주+)                                   │
│  └─ Port Manager MVP 개발                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: TypeScript 심화 (1~2주)

### 목표
- React + TypeScript 프로젝트 능숙하게 작성
- Java와 다른 TypeScript 특징 이해

### Week 1: TypeScript 핵심

#### Day 1-2: 기본 타입 시스템
```
학습 내용:
- 기본 타입 (string, number, boolean, array)
- 타입 추론
- Union 타입, Intersection 타입
- Type Alias vs Interface
```

**학습 자료:**
- [TypeScript for Java Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html) (30분)
- [TypeScript Handbook - Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) (1시간)

**실습:**
```typescript
// 간단한 타입 연습
type User = {
  id: number;
  name: string;
  email?: string;  // optional
};

function greet(user: User): string {
  return `Hello, ${user.name}`;
}
```

#### Day 3-4: 고급 타입
```
학습 내용:
- 제네릭 (Generics) - Java와 유사
- 유틸리티 타입 (Partial, Required, Pick, Omit)
- 조건부 타입
- 타입 가드
```

**학습 자료:**
- [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html) (1시간)

**실습:**
```typescript
// 제네릭 연습 (Java와 유사)
function identity<T>(arg: T): T {
  return arg;
}

// 유틸리티 타입
type PartialUser = Partial<User>;  // 모든 필드 optional
type UserName = Pick<User, 'name'>;  // name만 추출
```

#### Day 5-7: React + TypeScript
```
학습 내용:
- 컴포넌트 타입 정의
- Props, State 타이핑
- Event 핸들러 타입
- Custom Hook 타이핑
```

**학습 자료:**
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/) (필수)

**실습:**
```typescript
// React 컴포넌트 with TypeScript
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

const Button: React.FC<ButtonProps> = ({ label, onClick, disabled }) => {
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
};
```

### Week 1 체크포인트
- [ ] TypeScript 기본 타입 이해
- [ ] 제네릭 사용 가능
- [ ] React 컴포넌트에 타입 적용 가능
- [ ] 간단한 React + TS 프로젝트 생성

### Week 2: 실전 React + TypeScript

#### Day 1-3: 프로젝트 실습
```
실습 프로젝트: Todo 앱 (React + TS + Tailwind)
- 컴포넌트 분리
- 상태 관리 (useState, useReducer)
- Custom Hook 작성
```

#### Day 4-5: 상태 관리
```
학습 내용:
- useReducer with TypeScript
- Context API with TypeScript
- (선택) Zustand 기초
```

#### Day 6-7: 복습 및 정리
```
- Week 1-2 내용 복습
- 코드 리팩토링
- 다음 단계 준비
```

### Week 2 체크포인트
- [ ] Todo 앱 완성
- [ ] Custom Hook 작성 경험
- [ ] 타입 에러 없이 프로젝트 빌드

---

## Phase 2: Rust 기초 (3~4주)

### 목표
- Rust 소유권 시스템 이해
- 기본적인 Rust 프로그램 작성 가능
- Tauri 백엔드 코드 이해 및 수정 가능

### Week 3: Rust 시작

#### Day 1-2: 환경 설정 & 기본 문법
```
학습 내용:
- Rust 설치 (rustup)
- Cargo 사용법
- 변수, 상수, 데이터 타입
- 함수
```

**설치:**
```bash
# Rust 설치
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 확인
rustc --version
cargo --version
```

**학습 자료:**
- [The Rust Book Ch.1-3](https://doc.rust-lang.org/book/ch01-00-getting-started.html)

**실습:**
```rust
fn main() {
    let name = "DevToolkit";  // 불변 변수
    let mut count = 0;        // 가변 변수

    count += 1;
    println!("Building {} v{}", name, count);
}
```

#### Day 3-5: 소유권 (Ownership) - 가장 중요!
```
학습 내용:
- 소유권 규칙
- 이동 (Move)
- 복사 (Copy)
- 참조와 빌림 (References & Borrowing)
- 슬라이스
```

**학습 자료:**
- [The Rust Book Ch.4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) (필수, 여러 번 읽기)

**핵심 개념:**
```rust
// 소유권 이동
let s1 = String::from("hello");
let s2 = s1;  // s1 -> s2로 소유권 이동
// println!("{}", s1);  // 에러! s1은 더 이상 유효하지 않음

// 참조 (빌림)
let s1 = String::from("hello");
let len = calculate_length(&s1);  // s1을 빌려줌
println!("{} has length {}", s1, len);  // s1 여전히 유효

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

#### Day 6-7: Rustlings 연습
```
Rustlings: 작은 연습 문제 모음
- variables
- functions
- if
- primitive_types
- move_semantics (소유권)
```

**설치 & 실행:**
```bash
cargo install rustlings
rustlings init
cd rustlings
rustlings watch
```

### Week 3 체크포인트
- [ ] Rust 환경 설정 완료
- [ ] 변수, 함수 작성 가능
- [ ] 소유권 개념 이해 (완벽하지 않아도 OK)
- [ ] Rustlings variables ~ move_semantics 완료

### Week 4: Rust 구조체 & 열거형

#### Day 1-2: 구조체 (Struct)
```
학습 내용:
- 구조체 정의
- 메서드 정의 (impl)
- 연관 함수
```

**학습 자료:**
- [The Rust Book Ch.5](https://doc.rust-lang.org/book/ch05-00-structs.html)

**실습:**
```rust
struct PortInfo {
    port: u16,
    pid: u32,
    process_name: String,
}

impl PortInfo {
    // 생성자 (연관 함수)
    fn new(port: u16, pid: u32, process_name: String) -> Self {
        Self { port, pid, process_name }
    }

    // 메서드
    fn display(&self) -> String {
        format!("Port {} - PID {} ({})", self.port, self.pid, self.process_name)
    }
}
```

#### Day 3-4: 열거형 (Enum) & 패턴 매칭
```
학습 내용:
- 열거형 정의
- Option<T>
- Result<T, E>
- match 표현식
- if let
```

**학습 자료:**
- [The Rust Book Ch.6](https://doc.rust-lang.org/book/ch06-00-enums.html)

**실습:**
```rust
// Option - null 대신 사용
fn find_port(port: u16) -> Option<PortInfo> {
    // 찾으면 Some(info), 없으면 None
    None
}

// Result - 에러 처리
fn read_hosts_file() -> Result<String, std::io::Error> {
    std::fs::read_to_string("/etc/hosts")
}

// 패턴 매칭
match find_port(3000) {
    Some(info) => println!("Found: {}", info.display()),
    None => println!("Port not found"),
}
```

#### Day 5-7: 에러 처리 & 실습
```
학습 내용:
- panic! vs Result
- ? 연산자
- 커스텀 에러 타입
```

**학습 자료:**
- [The Rust Book Ch.9](https://doc.rust-lang.org/book/ch09-00-error-handling.html)

**실습:**
```rust
use std::fs;
use std::io;

fn read_config() -> Result<String, io::Error> {
    let content = fs::read_to_string("config.txt")?;  // ? 연산자
    Ok(content)
}

fn main() {
    match read_config() {
        Ok(config) => println!("Config: {}", config),
        Err(e) => eprintln!("Error: {}", e),
    }
}
```

### Week 4 체크포인트
- [ ] 구조체 정의 및 메서드 작성
- [ ] Option, Result 이해
- [ ] match 패턴 매칭 사용
- [ ] ? 연산자로 에러 전파
- [ ] Rustlings structs ~ error_handling 완료

### Week 5: Rust 모듈 & 컬렉션

#### Day 1-2: 모듈 시스템
```
학습 내용:
- 모듈 (mod)
- 파일 분리
- pub 가시성
- use 키워드
```

**학습 자료:**
- [The Rust Book Ch.7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

**프로젝트 구조:**
```
src/
├── main.rs
├── lib.rs
└── commands/
    ├── mod.rs
    ├── port.rs
    └── hosts.rs
```

#### Day 3-4: 컬렉션
```
학습 내용:
- Vec<T>
- String
- HashMap<K, V>
```

**학습 자료:**
- [The Rust Book Ch.8](https://doc.rust-lang.org/book/ch08-00-common-collections.html)

**실습:**
```rust
use std::collections::HashMap;

// Vector
let mut ports: Vec<PortInfo> = Vec::new();
ports.push(PortInfo::new(3000, 1234, "node".to_string()));

// HashMap
let mut env_vars: HashMap<String, String> = HashMap::new();
env_vars.insert("DATABASE_URL".to_string(), "localhost".to_string());
```

#### Day 5-7: 미니 프로젝트
```
실습: CLI 포트 스캐너
- 명령행 인자 파싱
- 시스템 명령 실행
- 결과 파싱 및 출력
```

### Week 5 체크포인트
- [ ] 모듈 분리 가능
- [ ] Vec, HashMap 사용
- [ ] CLI 프로그램 작성 경험
- [ ] Rustlings modules ~ collections 완료

### Week 6: Rust 심화 (선택)

#### 추가 학습 주제
```
- 트레이트 (Trait) - Java 인터페이스와 유사
- 제네릭
- 라이프타임 (필요할 때 학습)
- async/await (Tauri에서 필요)
```

**학습 자료:**
- [The Rust Book Ch.10](https://doc.rust-lang.org/book/ch10-00-generics.html)

### Week 6 체크포인트
- [ ] 트레이트 이해
- [ ] 제네릭 함수/구조체 작성
- [ ] Rustlings 전체 완료

---

## Phase 3: Tauri 기초 (2주)

### 목표
- Tauri 프로젝트 구조 이해
- Frontend-Backend 통신
- 시스템 명령 실행

### Week 7: Tauri 시작

#### Day 1-2: 환경 설정 & 첫 프로젝트
```
학습 내용:
- Tauri CLI 설치
- React + Tauri 프로젝트 생성
- 프로젝트 구조 이해
- 개발 서버 실행
```

**설치:**
```bash
# Tauri CLI
cargo install tauri-cli

# 프로젝트 생성
npm create tauri-app@latest
```

**학습 자료:**
- [Tauri - Create a Project](https://v2.tauri.app/start/create-project/)

#### Day 3-4: Commands (Frontend ↔ Backend)
```
학습 내용:
- #[tauri::command] 매크로
- invoke() 함수
- 인자 전달
- 결과 반환
```

**Backend (Rust):**
```rust
#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![greet])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**Frontend (TypeScript):**
```typescript
import { invoke } from '@tauri-apps/api/core';

const greeting = await invoke<string>('greet', { name: 'World' });
console.log(greeting);  // "Hello, World!"
```

**학습 자료:**
- [Tauri - Calling Rust from Frontend](https://v2.tauri.app/develop/calling-rust/)

#### Day 5-7: 시스템 명령 실행
```
학습 내용:
- std::process::Command
- 명령 실행 및 출력 캡처
- 에러 처리
```

**실습:**
```rust
use std::process::Command;

#[tauri::command]
fn get_ports() -> Result<String, String> {
    let output = Command::new("netstat")
        .args(["-ano"])
        .output()
        .map_err(|e| e.to_string())?;

    String::from_utf8(output.stdout)
        .map_err(|e| e.to_string())
}
```

### Week 7 체크포인트
- [ ] Tauri 프로젝트 생성
- [ ] Frontend에서 Rust 함수 호출
- [ ] 시스템 명령 실행 성공

### Week 8: Tauri 심화

#### Day 1-2: Tauri 플러그인
```
학습 내용:
- 플러그인 설치
- fs 플러그인 (파일 시스템)
- shell 플러그인
- dialog 플러그인
```

**학습 자료:**
- [Tauri Plugins](https://v2.tauri.app/plugin/)

#### Day 3-4: 상태 관리 & 이벤트
```
학습 내용:
- Tauri State
- Frontend ↔ Backend 이벤트
- 실시간 업데이트
```

#### Day 5-7: 미니 프로젝트
```
실습: 간단한 시스템 정보 앱
- CPU/메모리 정보 표시
- 실시간 업데이트
- 기본 UI
```

### Week 8 체크포인트
- [ ] Tauri 플러그인 사용
- [ ] 이벤트 통신 구현
- [ ] 미니 프로젝트 완성

---

## Phase 4: 실전 프로젝트 (2주+)

### 목표
- Port Manager MVP 개발
- 학습한 내용 실전 적용

### Week 9-10: Port Manager MVP

#### 기능 목표
```
MVP 범위:
- [x] 사용 중인 포트 목록 표시
- [x] PID, 프로세스 이름 표시
- [x] 새로고침 버튼
- [ ] 프로세스 종료 (추후)
```

#### Day 1-3: Backend 구현
```rust
// src-tauri/src/commands/port.rs

#[derive(Serialize)]
pub struct PortInfo {
    pub port: u16,
    pub pid: u32,
    pub process_name: String,
    pub protocol: String,
}

#[tauri::command]
pub fn get_ports() -> Result<Vec<PortInfo>, String> {
    // 플랫폼별 구현
    #[cfg(target_os = "windows")]
    return get_ports_windows();

    #[cfg(target_os = "linux")]
    return get_ports_linux();

    #[cfg(target_os = "macos")]
    return get_ports_macos();
}
```

#### Day 4-7: Frontend 구현
```typescript
// src/pages/PortManager/index.tsx

const PortManager: React.FC = () => {
  const [ports, setPorts] = useState<PortInfo[]>([]);

  const refresh = async () => {
    const result = await invoke<PortInfo[]>('get_ports');
    setPorts(result);
  };

  return (
    <div>
      <button onClick={refresh}>Refresh</button>
      <PortTable ports={ports} />
    </div>
  );
};
```

#### Week 9-10: 반복 개선
```
- UI 다듬기
- 에러 처리
- 필터/검색 추가
- 테스트
```

---

## 학습 리소스 정리

### 필수 (Must Read)

| 자료 | 용도 | 링크 |
|------|------|------|
| TypeScript for Java Programmers | TS 빠른 시작 | [링크](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html) |
| The Rust Book | Rust 필수 교재 | [링크](https://doc.rust-lang.org/book/) |
| Rustlings | Rust 연습 문제 | [링크](https://github.com/rust-lang/rustlings) |
| Tauri Docs | Tauri 공식 문서 | [링크](https://v2.tauri.app/) |

### 권장 (Recommended)

| 자료 | 용도 | 링크 |
|------|------|------|
| React TS Cheatsheet | React + TS 레퍼런스 | [링크](https://react-typescript-cheatsheet.netlify.app/) |
| Rust by Example | Rust 예제 중심 학습 | [링크](https://doc.rust-lang.org/rust-by-example/) |
| Tauri + React Tutorial | Tauri 튜토리얼 | [링크](https://dev.to/dubisdev/creating-your-first-tauri-app-with-react-a-beginners-guide-3eb2) |

### YouTube 채널

| 채널 | 내용 |
|------|------|
| Let's Get Rusty | Rust 튜토리얼 |
| Traversy Media | React/TS 튜토리얼 |
| Chris Courses | Tauri 튜토리얼 |

---

## 체크리스트 Summary

### Phase 1: TypeScript (Week 1-2)
- [ ] TypeScript 기본 타입 시스템
- [ ] 제네릭, 유틸리티 타입
- [ ] React + TypeScript 컴포넌트
- [ ] Todo 앱 프로젝트 완성

### Phase 2: Rust (Week 3-6)
- [ ] Rust 환경 설정
- [ ] 소유권 & 빌림 이해
- [ ] 구조체 & 열거형
- [ ] Option, Result 에러 처리
- [ ] 모듈 시스템
- [ ] Rustlings 완료

### Phase 3: Tauri (Week 7-8)
- [ ] Tauri 프로젝트 구조 이해
- [ ] Frontend ↔ Backend 통신
- [ ] 시스템 명령 실행
- [ ] 미니 프로젝트 완성

### Phase 4: 실전 (Week 9-10)
- [ ] Port Manager MVP
- [ ] 플랫폼별 구현
- [ ] UI 완성

---

## 팁 & 조언

### Rust 학습 팁
1. **소유권에서 막히면 정상** - 가장 어려운 부분, 시간 투자 필요
2. **컴파일러 메시지 읽기** - Rust 컴파일러는 친절함
3. **작은 프로그램부터** - CLI 도구로 시작
4. **Rustlings 꼭 하기** - 실습이 최고

### 학습 페이스
- 무리하지 말 것 (번아웃 주의)
- 이해 안 되면 다음날 다시 보기
- 완벽하게 이해 안 해도 다음 단계 진행 OK

### 막힐 때
- [Rust Users Forum](https://users.rust-lang.org/)
- [Stack Overflow - Rust](https://stackoverflow.com/questions/tagged/rust)
- [Tauri Discord](https://discord.com/invite/tauri)
