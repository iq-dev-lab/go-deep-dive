# 에러 처리 — error 인터페이스, errors.Is/As, panic의 진짜 비용

> "Go는 예외를 거부했다. 그 자리에 *값으로서의 에러* 와 *최후의 보루로서의 panic* 을 두었다. 단순해 보이는 이 분리가 모든 차이를 만든다."

---

## 🎯 핵심 질문

1. `error`는 왜 인터페이스인가? 단일 메서드뿐인데, 왜 더 복잡한 타입을 만들지 않았는가?
2. `errors.Is`와 `errors.As`는 내부적으로 어떻게 동작하는가? 어떤 비용이 있는가?
3. `fmt.Errorf("...%w", err)`로 래핑하면 메모리에 어떤 구조가 생기는가?
4. `panic`은 정확히 무엇을 하는가? 어떻게 호출 스택을 풀고, `recover`는 어떻게 그것을 잡는가?
5. Go의 에러 처리가 Java의 checked exception, Rust의 `Result<T, E>`와 다른 *근본적* 이유는?

---

## 🔍 왜 이게 존재하는가

```go
type error interface {
    Error() string
}
```

이게 전부입니다. 표준 라이브러리에서 가장 중요한 인터페이스가 *단 한 줄* 입니다. 왜 이렇게 만들었을까요?

**예외(exception)의 문제점**:
- 제어 흐름이 *비가시적*. 어떤 함수가 throw할지 호출자가 모름.
- 스택 unwinding이 *비싸고 예측 불가*.
- catch 누락이 *런타임 에러* 가 됨.
- Java의 checked exception은 *시그니처를 오염* 시키고 무시되기 일쑤.

**Go의 답**: 에러는 그냥 *값* 이다. 반환되고, 변수에 담기고, 다른 함수에 전달된다.

```go
data, err := os.ReadFile(path)
if err != nil {
    return fmt.Errorf("read config: %w", err)
}
```

규칙 1: *마지막 반환값으로 에러* 를 돌려준다.
규칙 2: *호출자가 즉시 검사* 한다.
규칙 3: 컨텍스트가 필요하면 *래핑* 한다.

코드가 장황해지지만, 제어 흐름이 *완전히 명시적* 입니다. 이게 Go가 받아들인 트레이드오프입니다.

---

## 😱 잘못된 이해

### Before 1: "에러는 그냥 문자열이다"

```go
return errors.New("something failed") // 너무 빈약함
```

문제: 호출 체인 위에서 *어떤 종류의 에러인지* 구별할 수 없습니다. `err.Error()` 문자열을 비교? 깨지기 쉽고, 국제화에도 약합니다.

올바른 방식: *타입* 으로 구별.

```go
type NotFoundError struct{ Key string }
func (e *NotFoundError) Error() string { return "not found: " + e.Key }

if errors.As(err, &nfe) { /* 타입 기반 처리 */ }
```

### Before 2: "panic은 예외처럼 써도 된다"

```go
func ReadConfig(path string) Config {
    data, err := os.ReadFile(path)
    if err != nil { panic(err) } // ❌
    ...
}
```

`panic`은 *프로그래머 버그* 또는 *복구 불가능한 상태* 에만 써야 합니다 (nil 디레퍼런스, 잘못된 상태 invariant 위반). 정상적인 에러 흐름에 panic을 쓰면:
- 호출자가 *어떻게 처리할지 모름* (예외 없으니 try/catch 패턴 없음)
- 스택 unwinding 비용이 큼 (defer 체인 실행)
- 디버깅이 어려움 (호출 스택이 *런타임에 동적으로* 풀림)

### Before 3: "errors.Is는 그냥 ==랑 같다"

```go
if err == sql.ErrNoRows { ... }      // 단일 비교
if errors.Is(err, sql.ErrNoRows) { } // 체인 검색
```

`==`는 *최상위 에러* 만 비교합니다. `fmt.Errorf("...: %w", sql.ErrNoRows)`로 래핑됐다면 `==` 비교는 실패합니다. `errors.Is`는 `Unwrap()` 체인을 따라가며 비교합니다. **`==` 비교는 거의 항상 잘못된 선택** 입니다.

---

## ✨ 올바른 이해와 패턴

### 핵심 4가지 함수

```go
errors.New("msg")                  // sentinel 에러
errors.Is(err, sentinel)           // 체인에서 특정 sentinel 찾기
errors.As(err, &targetVar)         // 체인에서 특정 타입 찾기
fmt.Errorf("ctx: %w", err)         // 컨텍스트 추가하며 래핑
```

### Sentinel 에러 패턴

```go
var (
    ErrNotFound = errors.New("not found")
    ErrTimeout  = errors.New("timeout")
)

// 사용
if err := lookup(k); err != nil {
    if errors.Is(err, ErrNotFound) {
        return defaultValue, nil
    }
    return zero, fmt.Errorf("lookup %s: %w", k, err)
}
```

### 타입 기반 에러

```go
type ValidationError struct {
    Field string
    Msg   string
}
func (e *ValidationError) Error() string { return e.Field + ": " + e.Msg }

var verr *ValidationError
if errors.As(err, &verr) {
    fmt.Println("invalid field:", verr.Field)
}
```

### 래핑 vs 새 에러

```go
// 좋음: 원인을 보존
return fmt.Errorf("save user %d: %w", id, err)

// 나쁨: 원인을 잃어버림 — errors.Is/As가 무력화됨
return fmt.Errorf("save user %d: %v", id, err)
```

`%w`와 `%v`의 차이가 결정적입니다. `%w`는 *Unwrap 체인을 만듭니다*, `%v`는 문자열로만 합칩니다.

### panic은 진짜 비상시에만

```go
// 적절한 panic
if cfg == nil {
    panic("config not initialized") // 프로그래머 버그
}

// 부적절한 panic
if !user.IsAdmin {
    panic("not authorized") // 정상적인 비즈니스 흐름
}
```

규칙: `panic`은 *결코 발생해서는 안 될 상태* 를 나타냅니다. 사용자 입력 검증, 네트워크 실패 같은 *예상 가능한* 실패는 `error`로.

---

## 🔬 내부 동작 원리

### `errors.Is`의 실제 구현

`src/errors/wrap.go`:

```go
func Is(err, target error) bool {
    if target == nil { return err == target }
    isComparable := reflectlite.TypeOf(target).Comparable()
    for {
        if isComparable && err == target { return true }
        if x, ok := err.(interface{ Is(error) bool }); ok && x.Is(target) {
            return true
        }
        switch x := err.(type) {
        case interface{ Unwrap() error }:
            err = x.Unwrap()
            if err == nil { return false }
        case interface{ Unwrap() []error }:
            // 다중 래핑 (1.20+)
            for _, e := range x.Unwrap() {
                if Is(e, target) { return true }
            }
            return false
        default:
            return false
        }
    }
}
```

핵심:
1. **반복적인 인터페이스 단언**. `Unwrap`/`Is` 메서드 존재 확인 → assertE2I 호출.
2. **`==` 비교는 comparable한 경우만** (`*errors.errorString`은 OK, 슬라이스 필드 있는 에러는 NO).
3. **선형 깊이 탐색**. 1.20+에서는 트리 탐색 (다중 래핑).

### `fmt.Errorf("%w", err)`가 만드는 구조

`fmt.Errorf`는 내부적으로 `*wrapError` 구조체를 반환:

```go
type wrapError struct {
    msg string
    err error
}
func (e *wrapError) Error() string  { return e.msg }
func (e *wrapError) Unwrap() error  { return e.err }
```

즉, 래핑은 *작은 구조체 한 개 + 한 번의 힙 할당* 입니다.

```
err1 = ErrNotFound (errors.errorString, sentinel)
    ↓ fmt.Errorf("ctx1: %w", err1)
err2 = &wrapError{msg:"ctx1: not found", err: err1}
    ↓ fmt.Errorf("ctx2: %w", err2)
err3 = &wrapError{msg:"ctx2: ctx1: not found", err: err2}
```

체인은 *링크드 리스트* 입니다. `Is`/`As`는 이 리스트를 *순회* 합니다. 깊이가 깊으면 비용이 누적됩니다.

### `panic` 메커니즘 (`runtime/panic.go`)

`panic(x)` 호출 시:

1. **`runtime.gopanic(x)` 호출**. 현재 고루틴의 `g.panicking` 카운터 증가.
2. **`_panic` 레코드를 스택에 push**. 어떤 값으로 panic됐는지 저장.
3. **defer 체인을 LIFO로 실행**. 각 defer 함수 호출.
4. **defer 안에서 `recover()` 호출 시**: `_panic.recovered = true`로 표시.
5. **모든 defer 실행 후**:
   - recovered면: defer 위 프레임으로 복귀
   - 아니면: `runtime.fatalpanic` → 모든 고루틴 정지, 스택 트레이스 출력, 프로세스 종료

### `recover`는 왜 defer 안에서만 동작하는가?

`recover`의 구현은 *호출자의 함수 프레임이 패닉 중인 함수의 defer인지* 검사합니다. 일반 호출에서 `recover()`는 그냥 `nil`을 반환합니다. defer로 호출된 함수의 첫 프레임이 *특별히 표시* 되어 있어야 동작합니다.

```go
func safe() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    doRisky()
    return nil
}
```

### panic의 비용

- **defer 자체의 비용**: 최근 Go (1.14+)는 "open-coded defer"로 *제로 비용에 가깝게* 최적화. 단, panic 경로에서는 여전히 메타데이터 사용.
- **스택 unwinding**: 호출 스택의 모든 프레임의 defer를 *각각 실행*. 깊은 스택에서는 수십~수백 μs.
- **GC 추적**: panic 값이 인터페이스에 박싱되어 *힙 할당* 발생 가능.

panic 한 번은 *수십 μs* 가 들 수 있습니다. 정상적 에러 반환(수십 ns)보다 *1000배 비쌉니다*.

---

## 💻 실험으로 확인하기

### 1. 래핑 체인을 시각화

```go
func main() {
    err := errors.New("root")
    for i := 0; i < 5; i++ {
        err = fmt.Errorf("wrap %d: %w", i, err)
    }
    // 체인 따라 출력
    for e := err; e != nil; {
        fmt.Printf("%T: %s\n", e, e.Error())
        u, ok := e.(interface{ Unwrap() error })
        if !ok { break }
        e = u.Unwrap()
    }
}
```

### 2. errors.Is의 깊이 비용

```go
func wrap(err error, depth int) error {
    for i := 0; i < depth; i++ {
        err = fmt.Errorf("layer %d: %w", i, err)
    }
    return err
}

func BenchmarkIsShallow(b *testing.B) {
    err := wrap(ErrSentinel, 1)
    for i := 0; i < b.N; i++ { _ = errors.Is(err, ErrSentinel) }
}

func BenchmarkIsDeep(b *testing.B) {
    err := wrap(ErrSentinel, 20)
    for i := 0; i < b.N; i++ { _ = errors.Is(err, ErrSentinel) }
}
```

### 3. panic vs error 반환

```go
func returnErr() error { return ErrFail }
func panicErr() { panic(ErrFail) }

func BenchmarkReturnErr(b *testing.B) {
    for i := 0; i < b.N; i++ {
        if err := returnErr(); err != nil { _ = err }
    }
}

func BenchmarkPanicRecover(b *testing.B) {
    for i := 0; i < b.N; i++ {
        func() {
            defer func() { recover() }()
            panicErr()
        }()
    }
}
```

---

## 📊 측정

전형적 결과 (Apple M2, Go 1.22):

| 연산 | ns/op | allocs/op |
|------|-------|-----------|
| `return err` (sentinel) | 1.0 | 0 |
| `fmt.Errorf("ctx: %w", err)` | 80 | 2 (wrapError 박싱) |
| `errors.Is` (깊이 1) | 5 | 0 |
| `errors.Is` (깊이 20) | 70 | 0 |
| `errors.As` (깊이 1, 타입 매치) | 12 | 0 |
| `errors.As` (깊이 20, 매치 실패) | 95 | 0 |
| `panic(err)` + `recover` | 800 | 1 (panic 값 박싱) |
| `panic` 깊은 스택 (defer 10개) | 5,000+ | 다수 |

핵심:
- **에러 반환은 사실상 무료**. nil 검사 한 번.
- **래핑은 80ns + 1 할당**. 핫 루프 안에서는 의식해야 함.
- **`errors.Is`/`As`는 깊이에 선형**. 보통은 무시 가능, 깊은 체인 + 핫 패스는 주의.
- **`panic`/`recover`는 에러 반환의 ~1000배**. 절대 정상 흐름에 쓰지 말 것.

---

## 🤔 트레이드오프

| 언어 | 에러 모델 | 시그니처 | 런타임 비용 |
|------|----------|---------|------------|
| **Go** | `(T, error)` 반환 + `panic` 최후 수단 | 명시적 | 거의 0 |
| **Rust** | `Result<T, E>` enum + `?` 연산자 | 명시적 | 거의 0, monomorphized |
| **Java checked** | `throws IOException` 강제 선언 | 명시적이지만 무시당함 | throw 시 스택 캡처 |
| **Java unchecked** | `RuntimeException` | 비가시적 | throw 시 스택 캡처 |
| **C++ exception** | `try/catch`, `noexcept` | 부분적 | throw 시 stack unwinding |
| **Python** | `try/except` | 비가시적 | throw 시 traceback 캡처 |

### Rust와 비교

```rust
fn read() -> Result<Config, Error> {
    let data = fs::read(path)?;  // ? 연산자가 에러를 자동 전파
    Ok(parse(&data)?)
}
```

Rust의 `Result<T, E>`는 *enum* 입니다. 컴파일 타임에 *완전성 검사* 가 가능합니다. Go는 인터페이스라 컴파일러가 "에러 처리 빠뜨림"을 검사하지 못합니다. 대신 `errcheck` 같은 정적 분석 도구로 보완.

- Rust 장점: 타입 안전, 패턴 매칭, monomorphization으로 박싱 없음
- Go 장점: 단순함, *구조적 인터페이스* 로 라이브러리 경계 유연
- Rust 비용: `Result`를 잘 다루려면 *trait 시스템* 을 이해해야 함

### Java checked exception과 비교

Java는 *시그니처에 명시* 했지만 결과적으로 실패한 실험으로 평가됩니다:
- 라이브러리 함수가 너무 많은 예외를 throw → `throws SomethingException` 폭증
- 개발자가 `try { ... } catch (Exception e) {}`로 *무시*
- 인터페이스 확장 시 *기존 구현체와 호환 깨짐*

Go는 같은 *명시성* 을 노렸지만 *값으로* 표현해 인터페이스 호환성을 유지했습니다.

### C++ exception과 비교

C++의 `try/catch`는 *zero-cost* 라고 광고됐지만:
- 정상 경로에서는 0이지만, throw 시 *수십~수백 μs* (stack unwinding 비용 큼)
- RAII 객체 소멸 호출, exception table 탐색, ABI 의존성
- 임베디드/실시간 시스템은 보통 예외를 *완전히 비활성화*

Go의 panic은 C++ exception과 비슷한 비용 구조이지만, **언어가 정상 흐름에 쓰지 말 것을 강조**해서 *예외적으로만* 발생.

핵심 통찰: **에러를 *값* 으로 다루는 것은 단순함의 승리지만, 코드의 장황함은 받아들여야 한다**. Go 커뮤니티는 이걸 *의도된 트레이드오프* 로 본다.

---

## 📌 핵심 정리

1. **`error`는 단일 메서드 인터페이스**. *구조적 타이핑* 덕분에 누구나 구현 가능.
2. **`fmt.Errorf("%w", err)` = `*wrapError` 한 개 할당**. Unwrap 체인을 만듦.
3. **`errors.Is`는 체인 순회 + `==` 비교**. 깊이에 선형. *문자열 비교 금지*.
4. **`errors.As`는 체인 순회 + 타입 단언**. target은 반드시 *포인터*.
5. **panic은 *프로그래머 버그* 용**. 정상적 실패에 쓰면 안 됨. 비용도 에러 반환의 1000배.
6. **recover는 defer 안에서만 동작**. 일반 호출에서는 `nil` 반환.
7. **nil 함정 (Ch1, Ch5.1과 다른 각도)**: 에러 인터페이스 변수에 *타입 있는 nil 포인터* 를 박싱하면 `err != nil`이 true가 됨. 함수 시그니처를 `error`로 통일하고 `nil`을 직접 반환하라.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 출력은?

```go
type MyErr struct{ Code int }
func (e *MyErr) Error() string { return "err" }

func getErr() error {
    var e *MyErr // nil 포인터
    return e
}

func main() {
    err := getErr()
    fmt.Println(err == nil)
}
```

<details>
<summary>💡 해설</summary>

**`false`**. `getErr`이 `*MyErr`을 `error` 인터페이스로 박싱할 때 `iface{tab: itab(error, *MyErr), data: nil}`이 생성됩니다. `tab`이 nil이 아니므로 인터페이스 값은 nil이 아닙니다.

해결책:
```go
func getErr() error {
    var e *MyErr
    if e == nil { return nil } // 명시적으로 nil 반환
    return e
}
```

또는 *애초에 `*MyErr` 변수를 두지 말고* 직접 `return nil`. 이 함정은 *Wrap 함수* 에서도 자주 발생: `func wrap(err error) error { return &myErr{cause: err} }` 안에서 `err`가 nil이어도 결과는 nil 아님.

</details>

**Q2.** `errors.Is(err, target)`이 *작동하지 않는* 경우는?

<details>
<summary>💡 해설</summary>

세 가지 주요 경우:

1. **`%v`로 래핑**: `fmt.Errorf("ctx: %v", err)`는 *문자열로 펼침*. Unwrap 체인 없음.
2. **comparable이 아닌 sentinel**: target이 슬라이스/맵 필드를 가진 구조체라면 `==` 비교 불가. `Is` 메서드를 직접 구현해야 함.
3. **커스텀 wrap 타입이 `Unwrap()` 메서드 미구현**: 자체 에러 타입에 `func (e *MyErr) Unwrap() error { return e.cause }`를 추가해야 체인 가능.

함정: 누가 어느 라이브러리에서 `%v`로 래핑했는지 *추적이 어려움*. `errcheck`, `errorlint` 같은 도구가 `%v + error` 패턴을 잡아줍니다.

</details>

**Q3.** 다음 두 패턴 중 어느 쪽이 더 빠른가? 왜?

```go
// A
defer func() {
    if r := recover(); r != nil {
        log.Print(r)
    }
}()

// B  
defer recoverAndLog()
func recoverAndLog() {
    if r := recover(); r != nil {
        log.Print(r)
    }
}
```

<details>
<summary>💡 해설</summary>

**B가 일반적으로 약간 빠릅니다**. Go 1.14+의 "open-coded defer" 최적화는 *defer 인자가 고정되고 호출이 직접* 인 경우 적용됩니다. 클로저(A)는 캡처 변수가 없어도 *함수 값* 으로 다뤄져 일부 최적화를 못 받을 수 있습니다.

하지만 차이는 *수 나노초* 수준. 진짜로 중요한 건:
- `recover`가 작동하려면 *defer가 panic-ing 프레임의 직속 자식* 이어야 함. 두 패턴 모두 충족.
- 핫 루프 안에 `defer`를 두면 안 됨 — 백분율 단위로 느려짐. 1.14의 open-coded defer도 panic 가능성이 있으면 fallback.

핵심 교훈: 마이크로 최적화보다 *defer/recover의 위치와 빈도* 가 훨씬 큰 영향을 미칩니다. 핫 패스에서는 *명시적 에러 반환* 이 항상 우선.

</details>

---

<div align="center">

**[⬅️ 이전: 제네릭 (1.18+)](./04-generics.md)** | **[홈으로 🏠](../README.md)**

</div>
