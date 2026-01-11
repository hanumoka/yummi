# 기술 스택 학습 분석

> Spring Java 개발자 관점에서의 DevToolkit 프로젝트 기술 학습 로드맵

## 결정 사항

**선택: Tauri + Rust**

| 항목 | 내용 |
|------|------|
| 프레임워크 | Tauri 2.0 |
| Backend | Rust |
| Frontend | React + TypeScript |
| 스타일링 | Tailwind CSS |
| 예상 학습 기간 | 6~8주 (Rust 기초 + Tauri) |

---

## 현재 보유 역량 vs 필요 역량

| 기술 | 현재 수준 | 필요 수준 | 학습 난이도 | 예상 기간 |
|------|-----------|-----------|-------------|-----------|
| **Java** | 상 | 불필요 | - | - |
| **React** | 중 | 중 | 이미 보유 | - |
| **TypeScript** | 낮음 | 중 | 쉬움 | 1~2주 |
| **Rust** | 없음 | 중~상 | **어려움** | 2~6개월 |
| **Tauri** | 없음 | 중 | 보통 | 2~3주 |
| **시스템 프로그래밍** | 낮음 | 중 | 보통 | 병행 학습 |

---

## 1. TypeScript

### 난이도: 쉬움 (1~2주)

Java 개발자에게 TypeScript는 **가장 배우기 쉬운 언어**입니다.

### Java와 유사점

```typescript
// TypeScript
class User {
  private name: string;
  private age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  greet(): string {
    return `Hello, ${this.name}`;
  }
}
```

```java
// Java - 거의 동일한 구조
public class User {
  private String name;
  private int age;

  public User(String name, int age) {
    this.name = name;
    this.age = age;
  }

  public String greet() {
    return "Hello, " + this.name;
  }
}
```

### 공통점
- 정적 타입 시스템
- 클래스, 인터페이스, 상속
- 중괄호, 세미콜론 문법
- OOP 개념 (캡슐화, 다형성, 상속)

### 차이점 (적응 필요)

| Java | TypeScript |
|------|------------|
| `String` | `string` (소문자) |
| `Integer, int` | `number` |
| `List<String>` | `string[]` 또는 `Array<string>` |
| Overloading | Union 타입 `string \| number` |
| `null` 체크 | 옵셔널 체이닝 `?.` |
| Getter/Setter | 직접 접근 또는 `get/set` |

### TypeScript 특유 기능

```typescript
// Union 타입
type ID = string | number;

// 옵셔널 프로퍼티
interface User {
  name: string;
  age?: number;  // 선택적
}

// 옵셔널 체이닝
const city = user?.address?.city;

// 타입 추론
const numbers = [1, 2, 3];  // number[] 자동 추론
```

### 학습 리소스
- [TypeScript for Java/C# Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html) (공식 문서, 필수)
- [From Java to TypeScript Guide](https://medium.com/@amarpreetbhatia/from-java-to-typescript-a-comprehensive-guide-for-java-developers-bafa5d0a826e)

---

## 2. Rust

### 난이도: 어려움 (2~6개월)

Rust는 이 프로젝트의 **가장 큰 학습 장벽**입니다.

### Java vs Rust 핵심 차이

| 개념 | Java | Rust |
|------|------|------|
| 메모리 관리 | GC (자동) | Ownership (수동, 컴파일러 검증) |
| Null 처리 | `null`, NPE | `Option<T>`, 컴파일 타임 체크 |
| 에러 처리 | Exception | `Result<T, E>` |
| 상속 | `extends`, `implements` | Trait (구현만, 상속 없음) |
| 동시성 | Thread, synchronized | Ownership으로 안전성 보장 |

### Ownership - 가장 어려운 개념

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1의 소유권이 s2로 이동

    // println!("{}", s1);  // 컴파일 에러! s1은 더 이상 유효하지 않음
    println!("{}", s2);     // OK
}
```

Java에서는 이런 개념이 없습니다:
```java
String s1 = "hello";
String s2 = s1;  // 참조 복사, 둘 다 유효
System.out.println(s1);  // OK
System.out.println(s2);  // OK
```

### Borrow Checker

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;      // 불변 참조 OK
    let r2 = &s;      // 불변 참조 OK
    // let r3 = &mut s;  // 에러! 불변 참조가 있을 때 가변 참조 불가

    println!("{}, {}", r1, r2);
}
```

### 학습 기간 (현실적 예상)

| 기간 | 수준 | 상태 |
|------|------|------|
| 1~2주 | 기본 문법 | 변수, 함수, 구조체 |
| 3~4주 | Borrow Checker와 씨름 | 컴파일 에러와 싸움 |
| 2개월 | 메모리 모델 이해 | "아하!" 모먼트 |
| 3~4개월 | Rust 관용구 익숙 | 자연스러운 코드 작성 |
| 5~6개월 | 생산적 개발 가능 | 실무 수준 |

### 학습 리소스
- [The Rust Book](https://doc.rust-lang.org/book/) - 공식 필수 교재
- [Rustlings](https://github.com/rust-lang/rustlings) - 실습 문제
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- YouTube: "Rust for Java Developers" 검색

---

## 3. Tauri

### 난이도: 보통 (2~3주, Rust 기초 후)

### Rust 없이도 가능한가?

**대부분의 경우 가능합니다!**

> "대부분의 웹 개발자는 Rust 코드 한 줄 없이 Tauri 앱을 만들고 배포할 수 있다"

### Tauri 플러그인 생태계

Rust 없이 사용 가능한 공식 플러그인:
- `@tauri-apps/plugin-fs` - 파일 시스템
- `@tauri-apps/plugin-shell` - 쉘 명령 실행
- `@tauri-apps/plugin-dialog` - 다이얼로그
- `@tauri-apps/plugin-sql` - SQLite
- `@tauri-apps/plugin-http` - HTTP 요청

### 우리 프로젝트에서 Rust 필요 여부

| 기능 | Rust 필요? | 이유 |
|------|------------|------|
| Port Manager | **필요** | 시스템 명령 실행 + 결과 파싱 |
| Hosts Manager | **필요** | 관리자 권한 파일 쓰기 |
| Env Manager | 부분 필요 | 파일 처리 (플러그인 활용 가능) |
| Docker Dashboard | **필요** | Docker Unix Socket API |

**결론:** 시스템 레벨 기능이 핵심이므로 Rust 학습 필요

### Tauri 기본 구조

```
my-app/
├── src/                 # Frontend (React)
│   ├── App.tsx
│   └── main.tsx
├── src-tauri/           # Backend (Rust)
│   ├── src/
│   │   └── main.rs      # Rust 진입점
│   ├── Cargo.toml       # Rust 의존성
│   └── tauri.conf.json  # Tauri 설정
└── package.json
```

### Frontend에서 Rust 호출

```typescript
// Frontend (TypeScript)
import { invoke } from '@tauri-apps/api/core';

const ports = await invoke('get_ports');
```

```rust
// Backend (Rust)
#[tauri::command]
fn get_ports() -> Vec<PortInfo> {
    // 시스템 명령 실행 및 결과 반환
}
```

### 학습 리소스
- [Tauri Official Docs](https://v2.tauri.app/)
- [Learn Tauri By Doing](https://dev.to/giuliano1993/learn-tauri-by-doing-part-1-introduction-and-structure-1gde)
- [Tauri + React Tutorial](https://dev.to/dubisdev/creating-your-first-tauri-app-with-react-a-beginners-guide-3eb2)

---

## 선택지 비교

### Option 1: Tauri + Rust (원래 계획)

| 항목 | 내용 |
|------|------|
| **앱 크기** | ~10MB |
| **메모리 사용** | ~30-40MB |
| **학습 기간** | 3~6개월 |
| **개발 속도** | 초기 느림, 후반 빨라짐 |
| **커리어 가치** | Rust 역량 추가 |

```
장점:
✅ Rust 학습 기회 (커리어에 도움)
✅ 앱 크기 작음
✅ 성능 우수
✅ 메모리 효율적
✅ 보안성 높음

단점:
❌ 학습 곡선 가파름
❌ 초기 개발 속도 느림
❌ 디버깅 어려움
❌ 커뮤니티 상대적으로 작음
```

### Option 2: Electron + Node.js (대안)

| 항목 | 내용 |
|------|------|
| **앱 크기** | ~120MB+ |
| **메모리 사용** | ~200-300MB |
| **학습 기간** | 2~4주 |
| **개발 속도** | 빠름 |
| **커리어 가치** | Node.js 심화 |

```
장점:
✅ JavaScript/TypeScript만으로 개발
✅ 학습 곡선 낮음
✅ 빠른 프로토타이핑
✅ 풍부한 npm 생태계
✅ 디버깅 쉬움

단점:
❌ 앱 크기 큼
❌ 메모리 사용량 높음
❌ Rust 학습 기회 없음
❌ 보안 취약점 가능성
```

### Option 3: 하이브리드 접근 (추천)

```
Phase 1: Electron으로 MVP 개발
         └─ 기능 검증, 빠른 결과물

Phase 2: Rust 학습 병행
         └─ The Rust Book, Rustlings

Phase 3: Tauri로 마이그레이션 (선택)
         └─ 성능/크기 개선 필요 시
```

```
장점:
✅ 빠른 결과물 확인
✅ 학습 부담 분산
✅ 실패해도 결과물 있음
✅ 점진적 마이그레이션 가능

단점:
❌ 두 번 개발하는 비용
❌ Electron과 Tauri API 차이
```

---

## 추천 학습 로드맵

### Tauri로 진행할 경우

| 주차 | 학습 내용 | 결과물 |
|------|-----------|--------|
| **1~2주** | TypeScript 심화 | React + TS 프로젝트 |
| **3~4주** | Rust 기초 (Book Ch.1-6) | 문법, 소유권 이해 |
| **5~6주** | Rust 심화 (Book Ch.7-10) | 모듈, 에러 처리, 제네릭 |
| **7~8주** | Tauri 기초 | Hello World 앱 |
| **9~10주** | Tauri + Rust 연동 | 시스템 명령 호출 |
| **11주~** | 실제 기능 개발 | Port Manager 시작 |

### Electron으로 진행할 경우

| 주차 | 학습 내용 | 결과물 |
|------|-----------|--------|
| **1주** | TypeScript 심화 | React + TS 익숙 |
| **2주** | Electron 기초 | Hello World 앱 |
| **3주** | Electron + React | 기본 앱 구조 |
| **4주~** | 실제 기능 개발 | Port Manager 시작 |

---

## 결론

| 목적 | 추천 |
|------|------|
| Rust 배우고 싶다 + 시간 여유 있다 | **Tauri** |
| 빠른 결과물 원한다 | **Electron** |
| 둘 다 원한다 | **하이브리드** |

---

## 참고 링크

### TypeScript
- [TypeScript for Java/C# Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)
- [From Java to TypeScript](https://medium.com/@amarpreetbhatia/from-java-to-typescript-a-comprehensive-guide-for-java-developers-bafa5d0a826e)

### Rust
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rustlings](https://github.com/rust-lang/rustlings)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust vs Java (JetBrains)](https://blog.jetbrains.com/rust/2025/08/01/rust-vs-java/)

### Tauri
- [Tauri Official Docs](https://v2.tauri.app/)
- [Do You Need Rust for Tauri?](https://tauritutorials.com/blog/do-you-need-to-know-rust-to-use-tauri)
- [Tauri GitHub Discussion](https://github.com/tauri-apps/tauri/discussions/3343)
- [Tauri vs Electron](https://www.dolthub.com/blog/2025-11-13-electron-vs-tauri/)
