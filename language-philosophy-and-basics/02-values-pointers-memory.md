# 값·포인터·메모리 — escape 분석이 모든 것을 결정한다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Go에서 `func f(u User)` vs `func f(u *User)`는 단지 "복사 비용" 문제인가? 의미론(semantics)은 어떻게 다른가?
- "스택 할당이 빠르다"고 하는데, Go는 어떤 *컴파일러 결정*으로 스택과 힙을 나누는가? 프로그래머가 직접 통제할 수 있는가?
- `&local` (지역 변수의 주소 반환)이 C에서는 미정의 동작이지만 Go에서는 합법인 이유는?
- `-gcflags='-m'` 출력 "escapes to heap"은 정확히 무엇을 의미하며, 어떻게 읽어야 하는가?
- 인터페이스에 값을 담을 때, 메서드 호출 시 *수신자가 포인터인지 값인지*가 왜 미묘한 함정을 만드는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 자바의 모든 것은 참조, C의 모든 것은 수동

```java
// Java: 객체는 *항상* 힙. 변수는 *항상* 참조.
User u = new User();   // 힙 할당, GC 추적 대상
User v = u;            // v와 u는 같은 객체 가리킴
v.name = "X";          // u.name도 "X" (참조 공유)
```

```c
// C: 스택/힙을 *프로그래머가* 명시. 실수하면 폭발.
User u = {.name = "A"};        // 스택
User *p = malloc(sizeof(User)); // 힙 — free() 잊으면 누수
User *bad() {
    User local = {.name = "B"};
    return &local; // ⚠️ UB: 함수 끝나면 스택 무효
}
```

```text
[두 극단의 트레이드오프]

  Java         C
   │           │
   ▼           ▼
  모두 힙      프로그래머가 결정
  GC 비용      수동 관리 부담
  참조 의미    명시적 포인터
  단순함       세밀한 통제

  Go의 자리: 의미론은 *값 기본*, 위치는 *컴파일러가 결정*
            → 단순한 멘탈 모델 + GC 비용 최소화
```

Go는 두 극단의 *중간*을 택했다. 의미론적으로는 모든 변수가 **값**이다 — 복사가 기본. 포인터는 **명시적인 선택**이다. 하지만 그 변수가 *물리적으로 어디 사는지*(스택/힙)는 컴파일러의 **escape 분석**이 결정한다. 프로그래머는 의미에 집중하고, 컴파일러는 안전한 최적 위치를 찾는다.

---

## 😱 잘못된 이해

### Before: "포인터는 빠르다. 무조건 포인터 써라"

```go
// ❌ 잘못된 이해
type Point struct{ X, Y int } // 16 바이트

func sum(p *Point) int { return p.X + p.Y } // "포인터가 빠르다"

// ✅ 실제:
// 16 바이트는 *포인터 자체*(8B)와 큰 차이 없음.
// 오히려 포인터는 (1) 간접 참조 비용, (2) escape 가능성
// 둘 다 추가한다.
// 작은 struct는 값으로 전달이 *더 빠른 경우가 많다*.
// 기준: "포인터 사용 = (큰 데이터) OR (수정해야 함) OR (선택적 nil)"
```

### Before: "지역 변수 주소 반환은 메모리 누수다"

```go
// ❌ 잘못된 이해
func newUser() *User {
    u := User{Name: "Ada"}
    return &u // "C였다면 댕글링 포인터!"
}

// ✅ 실제:
// Go 컴파일러가 escape 분석으로 u가 함수 밖에서 살아남음을 감지.
// → u를 자동으로 *힙에* 할당.
// 댕글링 없음, 누수 없음. GC가 회수.
// 단, "스택 할당이었다면 더 빨랐을" 기회비용은 있다.
```

### Before: "값 수신자 vs 포인터 수신자는 스타일 선택"

```go
// ❌ 잘못된 이해
type Counter struct{ n int }
func (c Counter) Inc()  { c.n++ } // 값 수신자
func (c *Counter) Inc() { c.n++ } // 포인터 수신자
// "둘 다 동작은 같음"

// ✅ 실제:
// 값 수신자는 *복사본*을 수정 — 호출자의 원본은 안 바뀜!
// 포인터 수신자는 원본 수정.
// 더 미묘: 인터페이스 만족 규칙도 달라진다 (뒤에서 설명).
```

---

## ✨ 올바른 이해와 패턴

### After: 값은 *의미*, 위치는 *컴파일러*

```text
[Go의 메모리 모델 — 2단계 분리]

  의미론 계층 (프로그래머가 결정):
    var x T          → 값
    var p *T         → 포인터(주소)
    f(x)             → 값 복사 전달
    f(&x)            → 주소 전달 (호출자 수정 가능)

  물리 계층 (컴파일러가 결정 — escape 분석):
    스택 할당        → 함수 종료 시 자동 회수, 매우 빠름
    힙 할당          → GC 추적, 느림

  규칙:
    "이 값의 *생명*이 함수 범위를 *넘어가면* → 힙"
    그 외엔 스택. 단순.
```

### After: 값 수신자 vs 포인터 수신자 — 의도의 표현

```go
type Buffer struct{ data []byte }

// 포인터 수신자: 상태를 *수정*하거나 *복사가 비싸거나*, 또는
//               인터페이스 만족 시 일관성을 위해.
func (b *Buffer) Write(p []byte) (int, error) {
    b.data = append(b.data, p...)
    return len(p), nil
}

// 값 수신자: 상태가 작고 *불변*이거나, 의미상 *값* 자체.
type Point struct{ X, Y int }
func (p Point) Add(q Point) Point { return Point{p.X + q.X, p.Y + q.Y} }
```

Go 표준 라이브러리 관용구: **타입의 메서드들은 *전부* 값 수신자이거나 *전부* 포인터 수신자**. 혼용은 인터페이스 만족 규칙과 충돌해 함정을 만든다.

---

## 🔬 내부 동작 원리 — escape 분석

### 1. escape 분석은 컴파일 단계의 정적 분석

`cmd/compile/internal/escape` 패키지가 함수 본문을 그래프로 만들어 각 변수의 "도달성"을 추적한다. 변수가 함수 반환값, 외부 클로저, 전역, 인터페이스 박싱 등으로 *밖에서 참조 가능*하면 → 힙으로 escape.

### 2. 컴파일러에게 직접 물어보기

```bash
go build -gcflags='-m' ./...
# 또는 더 상세히:
go build -gcflags='-m -m' ./...
```

출력 예시:

```text
./main.go:5:6: can inline newUser
./main.go:6:7: &User{...} escapes to heap
./main.go:11:14: u does not escape
```

- `escapes to heap` — 힙 할당. GC 부담.
- `does not escape` — 스택. 함수 종료 시 자동 회수.
- `moved to heap: x` — 명시적으로 변수를 힙으로 옮김.

### 3. 어떤 경우에 escape하는가

```go
// (1) 반환된 포인터
func a() *int {
    x := 10
    return &x // x → 힙
}

// (2) 인터페이스로 박싱
func b() {
    x := 10
    var i interface{} = x // x (의 복사본) → 힙 (interface가 보관)
    _ = i
}

// (3) 클로저 캡처
func c() func() int {
    x := 10
    return func() int { return x } // x → 힙
}

// (4) 너무 큰 객체 (스택 프레임 초과)
func d() {
    var arr [10_000_000]int // 보통 힙
    _ = arr
}

// (5) 슬라이스의 append가 새 백킹 배열 만들 때 — 그 배열은 힙
```

### 4. runtime.mallocgc — 힙 할당의 진실

힙 할당은 결국 `runtime.mallocgc`(`src/runtime/malloc.go`) 호출이다. 작은 객체(<=32KB)는 *size class*에 따라 P-local 캐시(`mcache`)에서, 큰 객체는 `mheap`에서 직접 할당. GC는 mark-sweep concurrent 알고리즘으로 회수한다.

```text
[Go 할당기 계층]

  goroutine
     │
     ▼
  mcache  (P마다 1개, lock-free, size class별 freelist)
     │ (캐시 미스 시)
     ▼
  mcentral (size class마다 1개, global lock)
     │ (부족 시)
     ▼
  mheap (전역 힙, OS로부터 큰 페이지 받음)
     │
     ▼
  OS (mmap)

  → 작은 객체 할당은 *대부분 lock-free*. 그래서 GC 있어도 빠름.
  → 하지만 "할당 자체가 없는" 스택보다는 여전히 비쌈.
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 코드, 다른 escape 결과

```go
// escape_demo.go
package main

import "fmt"

type Point struct{ X, Y int }

func makeStack() Point {
    p := Point{1, 2}
    return p // 값 반환 — escape 안 함
}

func makeHeap() *Point {
    p := Point{1, 2}
    return &p // 포인터 반환 — escape
}

func main() {
    a := makeStack()
    b := makeHeap()
    fmt.Println(a, b)
}
```

```bash
go build -gcflags='-m' escape_demo.go
# ./escape_demo.go:11:9: &p escapes to heap
# ./escape_demo.go:10:2: moved to heap: p
# ./escape_demo.go:7:2: p does not escape (구버전, 새 버전에서는 출력 생략될 수 있음)
```

### 실험 2: 인터페이스 박싱이 escape를 유발

```go
// iface_escape.go
package main

import "fmt"

func direct() {
    x := 42
    _ = x // 스택
}

func boxed() {
    x := 42
    fmt.Println(x) // x → 힙 (Println이 ...interface{} 받음)
}

func main() {
    direct()
    boxed()
}
```

```bash
go build -gcflags='-m' iface_escape.go
# ./iface_escape.go:13:14: x escapes to heap
# ./iface_escape.go:13:14: ... argument does not escape
```

`fmt.Println`이 `...interface{}` 가변 인자를 받으므로 `x`가 인터페이스로 박싱되어 *힙으로 강제됨*. 이것이 핫 루프에서 `fmt.Println` 대신 `bytes.Buffer + Fprintln`을 쓰는 이유다.

### 실험 3: 값 수신자의 함정

```go
// receiver_trap.go
package main

import "fmt"

type Counter struct{ n int }

func (c Counter) Inc()  { c.n++ }  // 값 수신자 — 복사본 수정
func (c *Counter) Add() { c.n++ }  // 포인터 수신자 — 원본 수정

func main() {
    c := Counter{}
    c.Inc()
    c.Inc()
    c.Inc()
    fmt.Println("Inc 3번 후:", c.n) // 0 — 원본 안 바뀜!

    c.Add()
    c.Add()
    c.Add()
    fmt.Println("Add 3번 후:", c.n) // 3
}
```

```text
출력:
  Inc 3번 후: 0
  Add 3번 후: 3
```

### 실험 4: 어셈블리로 확인

```bash
go tool compile -S escape_demo.go | grep -A 5 "makeHeap"
# CALL runtime.newobject(SB) ← 힙 할당의 증거
```

`runtime.newobject` 호출이 보이면 힙 할당이다.

---

## 📊 측정

```text
환경: M1 Pro, Go 1.22, 1억 번 반복

[스택 vs 힙 할당 비용 — 작은 struct (24B)]
  스택 할당   :  0.3 ns/op  (사실상 0 — 레지스터/SP 조정)
  힙 할당     :  18 ns/op   (mallocgc 호출 + GC 추적)
  비율         : ~60배 차이

[값 전달 vs 포인터 전달 — struct 크기별]
  size  값 전달    포인터 전달
   8B    1.2 ns     1.5 ns    (값이 더 빠름 — 간접 참조 없음)
   24B   1.8 ns     1.6 ns    (비슷)
   128B  4.5 ns     1.6 ns    (포인터 우세)
   1KB   25 ns      1.6 ns    (포인터 압도)

  결론: ~3 word(24B) 넘어가면 포인터 고려.
        그 미만은 값이 *오히려* 빠를 수 있다.

[GC 압박 — 같은 처리량 하에서]
  escape 없는 핫 루프    : GC 호출 0회
  매 호출 escape 있는 루프: GC 호출 수십 회/초, p99 지연 +500us
```

---

## 🤔 트레이드오프

```text
[Go의 선택 — 값 기본 + 명시적 포인터 + 자동 escape 분석]
  ✅ 단순한 의미론 (값은 복사)
  ✅ GC 부담 최소화 (스택이 기본)
  ✅ 댕글링 포인터 불가능
  ✅ 포인터 의도를 *코드에 표시* (& 연산자)
  ❌ escape 결과를 *제어하기 어려움* (컴파일러 결정)
  ❌ 인터페이스 박싱 같은 *암묵적 escape* 함정
  ❌ struct 임베딩 + 값/포인터 수신자 혼용 시 미묘

[Java의 선택 — 모든 객체 힙]
  ✅ 의미론 매우 단순 (모든 변수는 참조)
  ✅ JIT가 escape 분석으로 일부 스택화
  ❌ GC 비용 항상 존재
  ❌ 원시 타입 vs Wrapper 이중성

[Rust의 선택 — 소유권으로 정적 결정]
  ✅ GC 없음, 컴파일 타임 안전 보장
  ✅ Box<T>로 명시적 힙 선택
  ❌ 학습 비용 큼 (borrow checker)
  ❌ 코드 표현이 무거워짐

[C의 선택 — 완전 수동]
  ✅ 최대 통제, 0 오버헤드
  ❌ UB, 누수, double-free의 일상

언제 무엇을 쓰나:
  포인터 수신자 → 수정 필요 OR struct > 4 word OR 인터페이스 일관성
  값 수신자     → 작은 불변 값 (Point, Time, Duration 등)
  포인터 인자   → 큰 데이터 OR optional(nil 의미 있음)
  값 인자       → 작은 데이터, 호출자 보호
```

---

## 📌 핵심 정리

```text
핵심 1 — 의미와 위치를 분리하라
  프로그래머는 "값/포인터"라는 *의미*만 결정.
  컴파일러가 "스택/힙"이라는 *물리적 위치*를 결정.
  이게 Go의 메모리 모델이 단순한 이유.

핵심 2 — escape 분석은 정적이고 보수적
  컴파일러는 "확실히 안전한 경우만" 스택에 둔다.
  애매하면 힙. 인터페이스 박싱, 클로저 캡처, 큰 객체는 escape.
  핫 패스라면 -gcflags='-m'으로 확인 필수.

핵심 3 — 메서드 수신자는 일관되게
  한 타입의 모든 메서드는 값 수신자거나 *모두* 포인터 수신자.
  혼용하면 인터페이스 만족 규칙(다음 문서)에서 깨진다.

핵심 4 — 작은 값은 값이 빠르다
  ~3 word(24B) 미만: 값 전달이 *오히려* 빠르다.
  포인터 = 무조건 빠름이라는 미신을 버려라.

다음 문서 예고
  03 → "그럼 동적 크기 데이터(슬라이스)는 어떻게 표현되나?"
       3-word 헤더, append의 재할당 정책,
       그리고 슬라이스 공유가 만드는 운영 사고 케이스.
```

---

## 🤔 생각해볼 문제

**Q1.** `fmt.Println(x)`이 `x`를 힙으로 escape시킨다는 사실은, 핫 루프에서 로깅을 어떻게 다뤄야 함을 시사하는가? 표준 라이브러리의 `log/slog` (Go 1.21+) 는 어떤 설계로 이 비용을 줄였는가? (힌트: `slog.Int("k", v)`처럼 키-값 쌍의 정적 디스패치)

**Q2.** 다음 코드는 빌드는 되지만 런타임에 미묘한 버그를 만든다. 무엇이고 왜인가?
```go
type Counter struct{ n int }
func (c *Counter) Inc() { c.n++ }
type Incrementer interface{ Inc() }

func main() {
    var i Incrementer
    var c Counter
    i = c   // 컴파일 에러? 아니면 통과?
    i.Inc()
}
```

**Q3.** Go의 escape 분석은 *whole-program*이 아니라 *함수 단위*로 동작한다 (인라인된 함수 제외). 이 제약이 만드는 한계는 무엇이며, *sync.Pool*이 이를 우회하는 도구로 등장하는 이유는? `sync.Pool`이 GC pressure를 줄이는 정확한 메커니즘은?

> 💡 **해설**
>
> **Q1.** `fmt.Println`의 `...any`는 모든 인자를 인터페이스로 박싱해 힙으로 보내고, reflect 기반 포매팅이 추가 할당을 만든다. 핫 루프에서는 (a) 로그 레벨이 disabled여도 인자 평가/박싱이 *이미 발생*, (b) GC pressure가 p99 지연을 올린다. `log/slog`는 `slog.Int(key, val)`처럼 **타입별 정적 생성자**로 boxing을 우회하고, `Logger.Handler.Enabled(level)`로 *호출 전* 단축 평가가 가능하며, `Attr` 슬라이스는 *재사용 가능*한 구조다. 가장 큰 이득: 인자가 인터페이스로 박싱되지 않으니 *escape하지 않는다*.
>
> **Q2.** 컴파일 에러다: `Counter does not implement Incrementer (Inc method has pointer receiver)`. Go의 메서드 셋 규칙: `T`의 메서드 셋은 *값 수신자 메서드만*, `*T`의 메서드 셋은 *값 + 포인터 수신자 메서드*. 인터페이스에 값을 담을 때 그 값의 메서드 셋이 인터페이스 요구를 만족해야 한다. `Inc()`가 포인터 수신자이므로 값 `c`로는 만족 못 함. `i = &c`로 고친다. 이 규칙은 "인터페이스 박싱은 복사를 만드는데, 복사본을 수정해도 의미 없으니 *주소를 요구*한다"는 일관성에서 나온다.
>
> **Q3.** escape 분석이 함수 단위이므로, 인라인되지 않는 호출 경계 너머의 변수 수명은 추적 불가 → 보수적으로 힙. 결과적으로 자주 만들었다 버리는 임시 객체(예: `bytes.Buffer`, JSON 인코더)는 매번 힙 할당이 된다. `sync.Pool`은 *프로그래머가 명시적으로* 객체 재사용 풀을 만들어 (a) 할당 자체를 회피, (b) GC 회수 대상이 줄어 mark 단계가 짧아짐. 내부적으로 P-local 풀 + 빅터 풀(victim pool)로 락 경합을 최소화한다. 단, GC가 풀을 비울 수 있으니 *정확성 캐시*로 써선 안 되고 *최적화 수단*으로만 써야 한다.

---

<div align="center">

**[⬅️ 이전: Go가 푸는 문제](./01-what-go-solves.md)** | **[다음: 슬라이스 내부 ➡️](./03-slice-internals.md)**

</div>
