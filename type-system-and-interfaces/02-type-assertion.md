# 타입 단언 · 타입 스위치 — 런타임 타입 검사의 진짜 비용

> "타입 단언은 무료가 아니다. 그리고 type switch는 if 사슬도 jump table도 아닐 수 있다."

---

## 🎯 핵심 질문

1. `v.(T)`는 런타임에 정확히 무슨 일을 하는가? 어떤 필드를 비교하는가?
2. `v.(T)`와 `v, ok := v.(T)`의 어셈블리는 어떻게 다른가? `ok`가 추가되면 비용이 늘어나는가?
3. `switch v := i.(type)`는 컴파일러가 *연속 if* 로 펼치는가, 아니면 *jump table* 을 만드는가?
4. `interface → interface` 단언과 `interface → concrete` 단언은 비용이 다른가?
5. 타입 단언 결과를 캐시할 수 있는가? 컴파일러가 자동으로 해 주는가?

---

## 🔍 왜 이게 존재하는가

인터페이스는 *다양한 구체 타입* 을 한 변수 안에 담습니다. 하지만 가끔은 그 안에 *어떤 타입* 이 들어 있는지 알아야 합니다. JSON 파서가 `map[string]any`를 풀 때, `fmt.Sprintf`가 인자를 분기할 때, 에러 래핑을 풀 때 — 모두 *런타임 타입 검사* 가 필요합니다.

```go
func describe(i any) {
    switch v := i.(type) {
    case int:
        fmt.Println("int:", v*2)
    case string:
        fmt.Println("string:", len(v))
    case error:
        fmt.Println("error:", v.Error())
    default:
        fmt.Println("unknown")
    }
}
```

이 단순한 코드 뒤에서 컴파일러는 *어떻게 분기할지* 를 결정해야 하고, 런타임은 *eface/iface 헤더를 어떻게 비교할지* 를 알아야 합니다. 그 결정 방식이 성능을 좌우합니다.

---

## 😱 잘못된 이해

### Before 1: "타입 단언은 그냥 캐스팅이다"

```go
v := i.(int) // 패닉 가능!
```

C/C++의 `(int)x` 같은 캐스팅이 아닙니다. **런타임 타입 검사** 입니다. `i`의 동적 타입이 정확히 `int`가 아니면 `panic: interface conversion`. 비용은 *공짜가 아닙니다*. 어셈블리에서 `_type` 포인터 비교 + 분기가 들어갑니다.

### Before 2: "type switch는 항상 jump table이다"

C의 `switch`는 컴파일러가 jump table을 만드는 일이 흔하지만, Go의 type switch는 **거의 항상 선형 비교** 입니다. case가 많아져도 분기 트리/해시 디스패치로 자동 최적화되지 않습니다 (예외: 1.19+ 부터 일부 패턴에서 hash 기반 디스패치 제한적으로 도입).

### Before 3: "comma-ok가 패닉 버전보다 느리다"

```go
v, ok := i.(int)  // ok 형태
v := i.(int)      // 패닉 형태
```

둘 다 *같은 런타임 함수* 를 호출합니다. 차이는 결과 처리뿐입니다. ok 형태는 `panic` 호출이 *없어서* 오히려 약간 더 단순한 어셈블리를 만들기도 합니다. 안전성이 무료에 가깝습니다.

---

## ✨ 올바른 이해와 패턴

### 단언의 두 가지 형태

```go
// 1. 인터페이스 → 구체 타입
var w io.Writer = os.Stdout
f, ok := w.(*os.File) // (*itab의 _type == *os.File 확인)

// 2. 인터페이스 → 다른 인터페이스
var r io.Reader = os.Stdout
rw, ok := r.(io.ReadWriter) // (구체타입이 Write도 가지는지 확인)
```

두 번째가 더 비쌉니다. 새로운 `itab`을 *생성* 하거나 캐시에서 조회해야 하기 때문입니다.

### 핫 패스 패턴

```go
// 나쁨: 루프마다 단언
for _, v := range items {
    if s, ok := v.(Stringer); ok {
        out.WriteString(s.String())
    }
}

// 좋음: 사전 분류
strs, others := classify(items) // 한 번만 단언
for _, s := range strs { out.WriteString(s.String()) }
```

### type switch 작성 순서

```go
switch v := i.(type) {
case nil:        // 가장 먼저, 가장 싼 비교
case int:        // 자주 등장하는 케이스 위로
case string:
case fmt.Stringer: // 인터페이스 케이스는 가장 비싸 — 아래로
}
```

컴파일러가 case 순서를 *재배치하지 않습니다*. 작성 순서가 곧 실행 순서입니다.

---

## 🔬 내부 동작 원리

### 단언의 핵심: 타입 포인터 비교

`i.(T)`의 런타임 동작 (T가 구체 타입일 때):

```
[i가 eface인 경우 — i는 any]
1. eface.(_type) 로드
2. *T의 _type 포인터(컴파일러 상수)와 비교
3. 같으면 data를 T 포인터로 캐스트, 다르면 패닉(또는 ok=false)

[i가 iface인 경우 — i는 메서드 있는 인터페이스]
1. iface.tab 로드
2. tab._type 과 비교
```

런타임 함수 (`runtime/iface.go`):

```go
// 단순화
func assertE2T(t *_type, e eface) (r unsafe.Pointer) {
    if e._type != t {
        panic(&TypeAssertionError{...})
    }
    return e.data
}

func assertE2T2(t *_type, e eface) (r unsafe.Pointer, ok bool) {
    if e._type != t {
        return nil, false
    }
    return e.data, true
}
```

비교는 *포인터 동등성* 단 한 번입니다. `_type`은 프로세스 내에서 타입당 하나뿐이므로 안전합니다.

### 인터페이스 → 인터페이스 단언

`w.(io.ReadWriter)`는 더 복잡합니다 (`runtime/iface.go`의 `assertI2I`):

```go
func assertI2I(inter *interfacetype, i iface) iface {
    tab := i.tab
    if tab == nil {
        panic(...)
    }
    if tab.inter == inter { // 이미 같은 인터페이스면 그대로
        return i
    }
    // 새 itab 찾기/만들기 (getitab 호출, 캐시 사용)
    return iface{getitab(inter, tab._type, false), i.data}
}
```

핵심: **`getitab` 호출** 이 일어납니다. 캐시 히트면 빠르지만 *해시 조회* 가 들어갑니다. 단순 포인터 비교 한 번보다 훨씬 비쌉니다.

### type switch의 컴파일 결과

```go
switch v := i.(type) {
case int: ...
case string: ...
case io.Reader: ...
}
```

컴파일러는 대략 다음과 같이 펼칩니다 (의사 어셈블리):

```
MOVQ    i.tab_or_type, AX
CMPQ    AX, $type.int(SB)
JEQ     case_int
CMPQ    AX, $type.string(SB)
JEQ     case_string
// 인터페이스 케이스는 assertI2I 호출
MOVQ    AX, DI
CALL    runtime.assertI2I
TESTQ   ...
JNE     case_reader
JMP     default
```

**구체 타입 케이스는 포인터 비교**, **인터페이스 케이스는 함수 호출** 입니다. 후자가 훨씬 비쌉니다.

### `itab.hash` 와의 관계

`itab.hash`는 `_type.hash`의 복사본인데, 이는 **type switch 가속용** 입니다. 컴파일러가 충분히 많은 케이스를 만났을 때 (현재 구현은 보수적), `hash`로 1차 필터링을 한 뒤 포인터 비교로 확정합니다. 하지만 실제로 jump table 변환은 *대부분 발생하지 않습니다*. 케이스 수가 적고 패턴이 단순해서 컴파일러가 펼치기를 선택합니다.

---

## 💻 실험으로 확인하기

### 1. 단언의 어셈블리 보기

```go
//go:noinline
func assert(i any) int { return i.(int) }

//go:noinline
func assertOK(i any) (int, bool) { v, ok := i.(int); return v, ok }
```

```bash
go tool compile -S assert.go | less
```

`assert`에서는 `CALL runtime.panicdottypeE`가 false 경로에 들어 있고, `assertOK`는 그 호출이 없습니다.

### 2. type switch가 정말 선형인지

```go
func sw(i any) int {
    switch i.(type) {
    case int8: return 1
    case int16: return 2
    case int32: return 3
    case int64: return 4
    case uint8: return 5
    case uint16: return 6
    case uint32: return 7
    case uint64: return 8
    }
    return 0
}
```

```bash
go tool compile -S sw.go | grep -E "CMPQ|JEQ" | head -20
```

연속된 `CMPQ ..., type.intXX; JEQ ...` 시퀀스가 보일 것입니다. jump table은 *없습니다*.

### 3. 인터페이스 → 인터페이스 단언 비용

```go
type A interface{ A() }
type B interface{ A(); B() }
type T struct{}
func (T) A() {}
func (T) B() {}

func cast(a A) B { return a.(B) }
```

이 함수에서 `CALL runtime.assertI2I`가 등장합니다. 단순 단언이 *함수 호출* 로 컴파일된 것입니다.

---

## 📊 측정

```go
func BenchmarkAssertOK_Hit(b *testing.B) {
    var i any = 42
    for n := 0; n < b.N; n++ {
        if _, ok := i.(int); ok { _ = ok }
    }
}

func BenchmarkAssertOK_Miss(b *testing.B) {
    var i any = "x"
    for n := 0; n < b.N; n++ {
        if _, ok := i.(int); ok { _ = ok }
    }
}

func BenchmarkTypeSwitch4(b *testing.B) { /* 4 cases */ }
func BenchmarkAssertI2I(b *testing.B)   { /* 인터페이스 → 인터페이스 */ }
```

전형적인 결과 (Apple M2, Go 1.22):

| 연산 | ns/op | 설명 |
|------|-------|------|
| `i.(int)` ok 히트 | 0.6 | 포인터 비교 한 번 |
| `i.(int)` ok 미스 | 0.6 | 같은 비교, 결과만 false |
| type switch (4 case, 첫번째 매치) | 0.7 | 비교 1회 |
| type switch (4 case, 마지막 매치) | 1.6 | 비교 4회 |
| `i.(InterfaceB)` (itab 캐시 히트) | 4.8 | `assertI2I` 호출 + 해시 조회 |
| `i.(InterfaceB)` (첫 호출) | ~120 | `itab` 생성 (한 번만) |

요약:
- **구체 타입 단언은 1ns 미만**. 사실상 무료.
- **인터페이스 단언은 5~10배 비쌈**. 함수 호출 + 해시 조회.
- type switch는 *case가 많을수록 선형으로 느려짐*. 자주 매치되는 케이스를 위로.

---

## 🤔 트레이드오프

| 언어 | 런타임 타입 검사 | 비용 | 안전성 |
|------|---------------|------|-------|
| **Go** | `v.(T)`, `switch t := x.(type)` | 포인터 비교 ~1ns | comma-ok 형태로 안전 |
| **Java** | `instanceof`, pattern matching (17+) | JIT가 inline cache로 가속 | `ClassCastException` |
| **Rust** | `Any::downcast_ref`, `match` on enum | TypeId 비교 (~포인터 비교) | `Option<&T>` |
| **C++** | `dynamic_cast` | RTTI 트리 순회, 매우 비쌈 | `nullptr` or `bad_cast` |
| **TypeScript** | `typeof`/`instanceof` (런타임), 또는 컴파일 타임만 | 다양 | 어슬렁 |

Go가 특별한 점:
- **`dynamic_cast`보다 빠르다**. RTTI 트리를 타지 않고 *단일 포인터 비교* 만 함. 다중 상속이 없기 때문에 가능.
- **Java보다 단순하다**. JIT가 없으므로 inline cache 같은 동적 최적화는 없지만, AOT 코드 자체가 단순함.
- **Rust보다 동적이다**. Rust는 `enum`이 *닫힌 합 타입* 이라 컴파일러가 완전성을 검사. Go는 *열린 인터페이스* 라 default 케이스가 필요.

핵심 트레이드오프: **Go는 RTTI를 거의 무료 수준으로 만든 대신, 타입 시스템의 정적 보장을 일부 포기했다**. 빠르고 단순하지만, 런타임에 분기하는 코드가 늘어납니다.

---

## 📌 핵심 정리

1. **타입 단언 = 포인터 비교**. eface면 `_type` 한 번, iface면 `tab._type` 한 번.
2. **comma-ok는 무료**. 패닉 버전과 같은 런타임을 쓰며, 안전성을 공짜로 얻음.
3. **인터페이스 → 인터페이스 단언은 `getitab` 호출**. 캐시 히트라도 일반 단언보다 5~10배.
4. **type switch는 선형 비교**. 컴파일러는 jump table을 거의 만들지 않음. **자주 매치되는 case를 위에**.
5. **case 안의 인터페이스 타입은 비싸다**. 구체 타입 case가 우선.
6. `itab.hash`는 type switch 가속을 위한 보조 필드이지만, 실전에서 jump table 변환은 드물다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 함수의 비용 차이는?

```go
func f1(i any) bool { _, ok := i.(int); return ok }
func f2(i any) bool { _, ok := i.(io.Reader); return ok }
```

<details>
<summary>💡 해설</summary>

`f1`은 `i._type == type.int` 단일 비교, 약 1ns. `f2`는 `runtime.assertE2I2` 호출 + `getitab` 호출. itab이 이미 캐시되어 있어도 해시 조회 비용이 있어 약 5ns. *처음 보는 (io.Reader, 구체타입) 조합* 이라면 itab 생성 비용까지 더해져 수십~수백 ns.

`io.Reader`는 메서드가 하나뿐이라 빠르지만, 메서드가 많은 인터페이스(예: `database/sql.Result`)는 itab 생성 시 메서드 매칭이 더 오래 걸립니다.

</details>

**Q2.** 다음 type switch에서 `case nil`을 맨 아래로 옮기면 어떻게 되나?

```go
func describe(i any) string {
    switch v := i.(type) {
    case nil: return "nil"
    case int: return "int"
    case string: return "string"
    default: return "other"
    }
}
```

<details>
<summary>💡 해설</summary>

기능적으로는 동일합니다. 하지만 *모든 호출* 이 `nil` 케이스에 닿기 전에 `int`와 `string` 비교를 먼저 수행해야 합니다. `nil`은 `i.tab == nil` (또는 `eface._type == nil`)을 비교하는 *가장 싼 한 워드 비교* 입니다. 위에 두면 nil 호출은 1ns 이하로 끝나지만, 아래로 옮기면 매번 3번의 비교를 거칩니다.

또한 `case nil`이 *없으면* type switch는 nil 인터페이스에 대해 default로 갑니다 — 패닉이 아니라는 점도 함정입니다.

</details>

**Q3.** `interface{}`와 `any`는 동일하다고 알려져 있다. 하지만 다음 코드의 의미는?

```go
var a any = nil
var b interface{ M() } = nil

fmt.Println(a == nil)   // ?
fmt.Println(b == nil)   // ?
fmt.Println(a == b)     // ?
```

<details>
<summary>💡 해설</summary>

- `a == nil`: **true**. `a`는 eface이고 `_type == nil`, `data == nil`이라 nil로 비교됨.
- `b == nil`: **true**. `b`는 iface이고 `tab == nil`, `data == nil`. tab이 nil이면 nil로 인정.
- `a == b`: **true**. 둘 다 *모든 워드가 0* 인 nil 인터페이스. 비교 시 인터페이스끼리는 *동적 타입과 값* 으로 비교하는데, 둘 다 동적 타입 없음.

하지만 `var p *int; var i any = p; i == nil`은 **false** 입니다. eface의 `_type`이 `*int`로 설정되었기 때문. 이게 1장에서 본 nil 함정의 인터페이스 버전이고, *타입 단언으로 확인하는 습관* 이 안전합니다: `if v, ok := i.(*int); ok && v == nil { ... }`.

</details>

---

<div align="center">

**[⬅️ 이전: 인터페이스 동적 디스패치](./01-interface-dispatch.md)** | **[다음: 임베딩 ➡️](./03-embedding.md)**

</div>
