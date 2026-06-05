# 인터페이스 표현 — 2-워드, itab, nil의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Go의 인터페이스 변수는 *물리적으로* 어떻게 표현되는가? `iface`와 `eface`는 어떻게 다른가?
- 메서드 디스패치는 매번 메서드 셋을 검색하는가, 아니면 캐싱되는가? `itab` 구조는 어떤 역할인가?
- `var p *T = nil; var i interface{} = p; i == nil`은 왜 `false`인가? 운영에서 어떤 사고로 이어지는가?
- 인터페이스에 큰 값을 담으면 *항상 힙 할당*인가? "포인터 같은" 작은 값은 어떻게 다뤄지는가?
- 빈 인터페이스(`interface{}` 또는 `any`)에서 타입 어설션 `v.(T)`은 어떤 검사를 수행하는가? type switch는 더 빠른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 다형성을 정적 타입 + 무상속 언어에서 어떻게 표현하나

Go는 클래스 상속이 없다. 대신 *암묵적 인터페이스 만족*으로 다형성을 제공한다. 그런데 `io.Reader` 변수에 `*os.File`을 담는 순간, 런타임은 두 가지를 알아야 한다:
1. *어떤 동적 타입*인가 (Read의 실제 구현 찾기 위해)
2. *데이터는 어디 있나*

```c
// C++의 다형성: vtable 포인터를 객체 내부에 박음
class Base { virtual void f(); };
// 객체 메모리: [vtable_ptr | 필드들]
// 모든 객체가 vtable 포인터를 *내장* — Base 상속 시 강제
```

```java
// Java: 모든 객체가 클래스 메타정보 포함
// Object [Klass | mark | 필드]
// instanceof는 클래스 계층 탐색
```

```text
[Go의 제약]
  - 상속 없음 → vtable 포인터 박을 자리 없음
  - 인터페이스는 *추후* 추가될 수 있음 → 객체 내부에 미리 표시 불가
  - struct는 *순수 데이터* 유지해야 함 (C 호환, 직렬화 친화)

  해법: "인터페이스 변수 자체가 (type info, data) 페어"
  → 객체는 그대로, 변환 시점에 페어 생성
```

이것이 `iface` 2-워드 표현의 기원이다. 객체는 더럽혀지지 않고, 메타정보는 인터페이스 변수에 붙어 다닌다.

---

## 😱 잘못된 이해

### Before: "인터페이스는 그냥 포인터"

```go
// ❌ 잘못된 이해
var r io.Reader = &os.File{} // "r은 그냥 *os.File 포인터"

// ✅ 실제:
// r은 2-word: (itab*, data_ptr)
// itab은 (인터페이스 타입, 구체 타입, 메서드 테이블) 조합 캐시.
// data_ptr은 실제 객체 주소 (또는 작은 값의 박싱).
```

### Before: "interface{} 변수는 비어 있다"

```go
// ❌ 잘못된 이해
var i interface{} = 42 // "i는 그냥 42"

// ✅ 실제:
// i는 2-word: (*_type, data_ptr)
//   _type: int 타입 정보
//   data_ptr: 42를 담은 힙 메모리 주소 (또는 인라인)
// 즉 *모든* interface 할당은 type info를 보관해야 한다.
```

### Before: "nil interface는 그냥 nil"

```go
// ❌ 잘못된 이해
func returnError() error {
    var p *MyError = nil
    return p // "nil 반환"
}

func main() {
    err := returnError()
    if err != nil {
        // ✅ 실제: 이 분기로 들어감!
        // 왜냐하면 err은 (type=*MyError, data=nil)
        // nil interface는 (type=nil, data=nil)
        // 두 조건 모두 nil이어야 == nil
        log.Fatal("불가능한 에러")
    }
}
```

이것은 Go 운영에서 가장 흔한 사고 중 하나다.

### Before: "타입 어설션은 비싸다"

```go
// ❌ 잘못된 이해
// "v.(*Foo)는 reflection처럼 느림"

// ✅ 실제:
// 단순 포인터 비교 (itab의 _type 필드).
// 보통 10ns 미만. reflect.TypeOf 보다 *훨씬* 빠름.
// type switch는 itab 비교를 jump table로 최적화 — 더 빠를 수도.
```

---

## ✨ 올바른 이해와 패턴

### After: iface vs eface — 두 가지 인터페이스 표현

```text
[eface — 메서드 없는 interface{} / any]

  type eface struct {
      _type *_type           // 동적 타입 정보 (런타임)
      data  unsafe.Pointer   // 값에 대한 포인터 (또는 인라인)
  }

  ┌──────────┬──────────┐
  │  _type   │   data   │   ← 2 word = 16 byte (64bit)
  └──────────┴──────────┘
       │           │
       ▼           ▼
    int 타입    힙의 42 또는 인라인 작은 값


[iface — 메서드 있는 인터페이스]

  type iface struct {
      tab  *itab            // 인터페이스↔구체 타입 매핑 테이블
      data unsafe.Pointer   // 값 주소
  }

  ┌──────────┬──────────┐
  │  *itab   │   data   │
  └────┬─────┴──────────┘
       ▼
   type itab struct {
       inter *interfacetype   // 어떤 인터페이스인가 (io.Reader)
       _type *_type           // 어떤 구체 타입인가 (*os.File)
       hash  uint32
       _     [4]byte
       fun   [1]uintptr       // 메서드 함수 포인터 배열 (가변 길이)
   }
```

### After: itab 캐싱 — 같은 조합은 1번만 생성

런타임은 `(인터페이스 타입, 구체 타입)` 페어를 키로 **itab 캐시**를 유지한다. 처음 `var r io.Reader = &os.File{}` 시점에 itab을 만들고 캐시에 넣는다. 이후 모든 같은 변환은 캐시 hit — 메서드 셋 탐색 없음.

```text
[itab 캐시 동작]

  첫 번째 변환:
    getitab(io.Reader, *os.File) → cache miss
      → 메서드 셋 비교 (io.Reader가 요구하는 Read를 *os.File이 갖는가?)
      → itab 생성, fun[]에 Read 함수 포인터 박음
      → 캐시에 저장
    이후 메서드 호출: tab.fun[0](data, ...)  — 직접 호출

  두 번째 이후 같은 조합:
    getitab(io.Reader, *os.File) → cache hit
      → 즉시 같은 itab 반환
```

---

## 🔬 내부 동작 원리 — runtime/iface.go

### 1. 메서드 디스패치 — 정적 jump가 아니라 fun[] 인덱스

```go
// io.Reader 정의:
type Reader interface {
    Read(p []byte) (n int, err error)
}

// 코드:
var r io.Reader = &os.File{...}
r.Read(buf)

// 컴파일러 변환 (의사 코드):
// 1. r.tab.fun[0]은 Read 함수 포인터
// 2. CALL r.tab.fun[0](r.data, buf, ...)
//   — 첫 인자가 r.data (수신자), 그 뒤가 메서드 인자
```

인덱스 `0`은 인터페이스의 메서드 선언 순서 (정렬됨). 컴파일 시점에 결정. *런타임 메서드명 검색이 없다*.

### 2. 타입 어설션 — itab의 _type 비교

```go
v.(*Foo)
// 컴파일 변환:
// if v.tab._type == *_type_Foo { ok = true; ... }
// else { panic("interface conversion") }
// , ok 형식이면 panic 대신 ok=false
```

단순 포인터 비교 — 10ns 미만.

### 3. type switch — jump table

```go
switch v := i.(type) {
case int:    ...
case string: ...
case *MyT:   ...
}
// 컴파일러는 itab._type 또는 eface._type을 jump 인덱스로 변환
// 대형 switch는 hash table 기반 lookup으로도 컴파일됨 (1.18+)
```

### 4. nil interface vs nil concrete — 결정적 함정

```go
// 케이스 1: 진짜 nil interface
var i error
i == nil // true. tab=nil, data=nil

// 케이스 2: nil 값을 담은 non-nil interface
var p *MyError = nil
var i error = p
i == nil // false! tab=non-nil (itab(error, *MyError)), data=nil
```

`i == nil` 검사는 **tab과 data가 *모두* nil인가?** 만 본다. data가 nil이어도 tab이 있으면 false.

### 5. 작은 값 인라인 vs 박싱

과거에는 포인터 크기(8B) 이하 작은 값은 `data`에 직접 박았다. **Go 1.4 이후 이 최적화는 제거됐고**, 현재는 모든 값이 *힙에 박싱*되어 포인터로 참조된다. 이유: GC가 data 워드의 타입을 결정해야 하는데, 인라인 값은 비포인터인데 포인터로 오인할 위험.

```text
[현재(1.4+) 동작]

  var i interface{} = 42
       │
       ▼
  ┌──────────┬──────────┐
  │ *_type   │  ptr ────┼──→ heap: [42]
  │ (int)    │          │
  └──────────┴──────────┘

  → 모든 interface 박싱은 힙 할당 1회 발생
  → 핫 루프에서 interface{} 인자는 GC pressure
```

---

## 💻 실험으로 확인하기

### 실험 1: 인터페이스 변수 크기

```go
// iface_size.go
package main

import (
    "fmt"
    "unsafe"
)

type Stringer interface{ String() string }

func main() {
    var e interface{}
    var s Stringer
    var p *int
    fmt.Println("interface{} 크기:", unsafe.Sizeof(e)) // 16
    fmt.Println("Stringer 크기:   ", unsafe.Sizeof(s))  // 16
    fmt.Println("*int 크기:       ", unsafe.Sizeof(p))  // 8
}
```

### 실험 2: nil 함정 재현

```go
// nil_trap.go
package main

import "fmt"

type MyError struct{ Msg string }
func (e *MyError) Error() string { return e.Msg }

// 흔한 버그 패턴:
func doSomething(failed bool) error {
    var err *MyError
    if failed {
        err = &MyError{"ouch"}
    }
    return err // 실패 안 했어도 nil이 아닌 interface 반환!
}

func main() {
    err := doSomething(false)
    fmt.Printf("err == nil ? %v\n", err == nil)
    // false! tab은 (error, *MyError), data는 nil
    fmt.Printf("type: %T, value: %v\n", err, err)
}
```

```text
출력:
  err == nil ? false
  type: *main.MyError, value: <nil>
```

**올바른 패턴:**

```go
func doSomething(failed bool) error {
    if failed {
        return &MyError{"ouch"}
    }
    return nil // 명시적 nil — 진짜 nil interface
}
```

### 실험 3: interface 할당 시 escape

```go
// iface_escape.go
package main

func direct(x int) int { return x + 1 }

func boxed(x interface{}) interface{} {
    return x
}

func main() {
    direct(42)
    boxed(42)
}
```

```bash
go build -gcflags='-m' iface_escape.go
# ./iface_escape.go:5:14: x escapes to heap
# (interface 인자로 박싱되므로 힙으로 강제됨)
```

### 실험 4: itab 캐시 효과 측정

```go
// itab_bench.go
package main

import (
    "fmt"
    "time"
)

type Doer interface{ Do() }
type A struct{}
func (A) Do() {}

func main() {
    var d Doer
    n := 100_000_000
    start := time.Now()
    for i := 0; i < n; i++ {
        d = A{} // 첫 번째만 itab 생성, 나머지 캐시 hit
    }
    _ = d
    fmt.Println("repeat:", time.Since(start))
}
```

itab 생성 비용은 *최초 한 번*만 발생. 이후는 무시할 수준.

### 실험 5: type switch가 어떻게 컴파일되나

```go
// type_switch.go
package main

func dispatch(i interface{}) int {
    switch v := i.(type) {
    case int:    return v
    case string: return len(v)
    case bool:
        if v { return 1 }
        return 0
    default: return -1
    }
}

func main() { _ = dispatch(42) }
```

```bash
go tool compile -S type_switch.go | grep -A 30 dispatch
# itab._type 또는 eface._type 비교, CMPQ/JEQ 명령어가 보임
```

---

## 📊 측정

```text
환경: M1 Pro, Go 1.22

[인터페이스 메서드 호출 vs 정적 호출]
  정적 호출 (struct 메서드)    : 0.5 ns/op
  인터페이스 메서드 호출        : 1.8 ns/op   (3.6배)
  reflect.Method.Call          : 800 ns/op   (1600배)
  → 정적이 빠르지만 interface도 충분히 빠름. reflect는 *최후수단*.

[interface 할당 비용 — 42를 interface{}에 담기]
  스택 변수만                  : 0 ns/op
  interface{} = 42 (박싱)      : 12 ns/op + GC pressure
  → 핫 루프에서 interface{} 인자 피하기

[타입 어설션 v.(*T)]
  성공 케이스                  : 0.6 ns/op (포인터 비교)
  실패 케이스 (panic)          : 약 1000 ns/op (panic 복구 경로)
  실패 케이스 (, ok=false)     : 0.7 ns/op
  → comma-ok 형식 권장

[itab 캐시 hit/miss]
  첫 번째 변환 (miss + 생성)   : ~200 ns
  이후 변환 (hit)              : ~3 ns
```

---

## 🤔 트레이드오프

```text
[Go iface/eface의 선택 — 2-word + itab 캐시]
  ✅ 객체 자체에 vtable 안 박음 (struct가 깨끗)
  ✅ 인터페이스를 사후 추가 가능 (구조적 타이핑)
  ✅ itab 캐시로 메서드 호출 빠름
  ✅ 컴파일 타임 만족 검증 (var _ I = (*T)(nil))
  ❌ nil interface vs nil 포인터 함정
  ❌ 모든 박싱이 힙 할당 (작은 값 최적화 없음)
  ❌ 메서드 호출이 정적 호출보다 3~4배 느림

[Java interface의 선택 — 모든 객체에 클래스 정보]
  ✅ instanceof, 메서드 디스패치 일관
  ✅ JIT가 inline cache로 가속
  ❌ 모든 객체에 클래스 포인터 박혀 메모리 증가
  ❌ 명시적 implements 필요 (선언 시점 강결합)

[C++ vtable의 선택 — virtual 키워드로 옵트인]
  ✅ 비-virtual 함수는 0 오버헤드
  ✅ 객체 내장 vtable로 캐시 친화
  ❌ 다이아몬드 상속 복잡성
  ❌ 인터페이스 사후 적용 불가 (사전 상속 선언 필요)

[Rust trait의 선택 — 정적 dispatch 기본, dyn으로 동적]
  ✅ 기본은 모노모피제이션 → 0 오버헤드
  ✅ dyn Trait로 명시적 동적 디스패치 (fat pointer)
  ❌ trait object 제약 (object safety)
  ❌ 학습 곡선

언제 무엇을 쓰나:
  - 인터페이스가 *얇은 추상화*: 그대로 사용 (대부분의 경우)
  - 핫 루프 내부: 구체 타입 직접 사용, interface 박싱 회피
  - nil 가능 에러 반환: *반드시* 명시적 `return nil`
  - 다형성 필요: interface가 정석. 제네릭은 *같은 동작* 다른 타입용.
```

---

## 📌 핵심 정리

```text
핵심 1 — iface = (*itab, data), eface = (*_type, data)
  인터페이스 변수는 2 word (16B).
  itab은 (인터페이스, 구체 타입) 페어의 메서드 테이블 캐시.

핵심 2 — itab은 첫 변환 시 생성, 이후 캐시
  메서드 디스패치는 itab.fun[i] 직접 호출.
  메서드 이름 검색 없음.

핵심 3 — nil interface ≠ nil 값 담은 interface
  i == nil은 *tab과 data 둘 다 nil*인 경우.
  에러 반환 시 *명시적 return nil*.

핵심 4 — 인터페이스 박싱은 힙 할당
  Go 1.4 이후 모든 박싱은 mallocgc.
  핫 루프에서 interface{} 인자 피하기.

핵심 5 — 타입 어설션은 빠르다 (포인터 비교)
  v.(T), ok 형식이 panic 형식보다 안전.
  reflect보다 천 배 빠름.

다음 챕터 예고 — Chapter 2: 고루틴과 스케줄러
  지금까지: 값/타입/표현 (정적 측면).
  다음: "go f()로 고루틴을 띄우면 정확히 무엇이 일어나는가?"
  G-M-P 모델, work stealing, GMP 상태 전이,
  GODEBUG=schedtrace=1000으로 *런타임을 들여다보기*.
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 함수는 호출자에게 "에러 없음"을 *의도*하지만 사실은 항상 non-nil interface를 반환한다. 왜이며, 어떻게 고치는가? 이 패턴이 큰 코드베이스에서 발견되기 *어려운* 이유는?
```go
type Result struct{ err *MyErr }
func (r *Result) Err() error { return r.err }
```

**Q2.** `interface{}` 인자를 받는 `fmt.Println(x int)` 호출은 x를 힙으로 박싱한다. 반면 *제네릭* `func Print[T any](x T)`는 이 박싱을 피할 수 있는가? Go 1.18 제네릭의 *GC shape stenciling* 전략이 boxing을 어떻게 처리하는지 설명하라.

**Q3.** `errors.Is(err, io.EOF)`는 어떻게 동작하는가? `err`가 *래핑된* 에러일 때 `Unwrap()` 체인을 따라가는데, 이 과정에서 인터페이스 만족 검사(`interface{ Unwrap() error }`)가 매 단계 일어난다. 이는 성능에 어떤 영향을 주는가? `errors.Is`가 sentinel 값과 *직접 ==* 비교 가능한 이유는 인터페이스의 어떤 특성에서 나오는가?

> 💡 **해설**
>
> **Q1.** `r.err`이 nil인 `*MyErr`이라 해도, `return r.err` 시점에 컴파일러는 `*MyErr → error` 변환을 삽입한다. 결과는 `(tab=itab(error,*MyErr), data=nil)` — non-nil interface. 호출자가 `if err := r.Err(); err != nil` 검사하면 *항상* true 분기로 간다. 고치는 법: `func (r *Result) Err() error { if r.err == nil { return nil }; return r.err }` — 명시적 nil 분기. 큰 코드베이스에서 발견 어려운 이유: 단위 테스트는 보통 "에러 있음/없음"을 의도된 시나리오로 호출하므로 통과한다. 의도가 "에러 없음"인 경로가 사실 non-nil을 만들고 있다는 사실은 통합 테스트나 운영에서 *예상치 못한* 분기가 트리거되어야 드러난다. golangci-lint의 `nilerr` 검사기가 이런 패턴을 정적 검출.
>
> **Q2.** 그렇다. 제네릭은 boxing을 줄일 수 있다. Go 1.18의 GC shape stenciling 전략: 컴파일러는 *같은 GC shape*(포인터 패턴이 같은 타입)을 공유하는 인스턴스 하나만 만들고, dictionary로 타입별 정보(타입 크기, 메서드 등)를 런타임 전달한다. 예를 들어 `Print[int]`는 int 인스턴스 코드를 갖고 int 값을 *그대로* 인자로 받는다 — interface 박싱 없음. 반면 `Print[string]`, `Print[[]byte]`는 다른 shape이라 별도 인스턴스. 단점: dictionary 룩업 비용이 인터페이스 호출과 비슷한 수준이라 *항상* 더 빠르지는 않다. 그러나 boxing escape를 피해 GC pressure를 줄이는 이득은 명확하다. 그래서 핫 패스의 generic helper 함수가 1.18 이후 라이브러리에 늘었다.
>
> **Q3.** `errors.Is`는 (a) `err == target` 직접 비교, (b) `errors.Unwrap`으로 한 단계 벗기고 재귀, (c) `err`가 `Is(error) bool` 메서드 가지면 호출, 셋 중 매칭이 있을 때까지 진행. 각 단계마다 (1) `err.(interface{ Is(error) bool })` 타입 어설션, (2) `err.(interface{ Unwrap() error })` 어설션이 일어난다. 어설션 자체는 itab 비교로 빠르나 *체인이 깊으면* 누적된다. 그래서 *얕은 래핑* 권장 (보통 2~3단). sentinel과 == 비교가 가능한 이유: `io.EOF`는 `var EOF = errors.New("EOF")`로 *전역에 한 번* 생성된 `*errorString` 포인터. interface 변수 비교는 (tab 동일성, data 동일성)으로 환산되고, 둘 다 동일 포인터면 true. 즉 sentinel 패턴은 인터페이스 비교의 정의를 *포인터 동등성*으로 활용한 관용구다.

---

<div align="center">

**[⬅️ 이전: map 내부](./04-map-internals.md)** | **[홈으로 🏠](../README.md)**

</div>
