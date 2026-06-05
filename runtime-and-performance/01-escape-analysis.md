# escape 분석 — 컴파일러는 어떻게 스택과 힙을 결정하는가

## 🎯 핵심 질문

1. Go 컴파일러는 어떤 기준으로 변수를 **스택** 또는 **힙**에 할당하는가?
2. `-gcflags='-m -m'`이 보여주는 출력의 각 줄은 정확히 무엇을 의미하는가?
3. 포인터를 반환하면 *반드시* 힙으로 가는가? 슬라이스/맵/채널은?
4. escape를 피하기 위한 실전 패턴(pre-allocation, sync.Pool, value receiver)은 어떻게 적용하는가?
5. Go의 escape 분석은 Java HotSpot의 escape analysis나 Rust의 borrow checker와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

Go는 GC 언어다. 그런데도 short-lived 변수까지 모두 힙에 올리면 GC 압력이 폭발한다. 반대로 모든 걸 스택에 두면, 함수가 리턴한 뒤에도 살아남아야 하는 객체를 다룰 수 없다.

**escape 분석(escape analysis)**은 컴파일러가 컴파일 타임에 "이 변수의 수명이 현재 함수 프레임을 벗어나는가?"를 정적으로 판단하는 패스다. 벗어난다면 힙, 아니면 스택.

```go
package main

type User struct {
    Name string
    Age  int
}

// (A) 값을 반환 → 스택 (복사됨)
func newUserVal() User {
    u := User{Name: "Alice", Age: 30}
    return u
}

// (B) 포인터를 반환 → 힙 (escape)
func newUserPtr() *User {
    u := User{Name: "Bob", Age: 25}
    return &u
}

// (C) 함수 내부에서만 사용 → 스택
func sumAges() int {
    users := []User{{"A", 10}, {"B", 20}}
    total := 0
    for _, u := range users {
        total += u.Age
    }
    return total
}
```

`go build -gcflags='-m'`을 돌리면:

```text
./main.go:14:2: moved to heap: u
./main.go:19:14: []User{...} does not escape
```

(B)의 `u`는 힙으로 이동했다. 호출자가 포인터를 통해 함수가 끝난 뒤에도 접근하기 때문이다. (C)의 슬라이스 리터럴은 함수 안에 갇혀 있으므로 스택에 그대로 남는다.

이 결정 하나하나가 **alloc/op**를 좌우한다. 핫패스에서 우연한 escape 하나가 초당 수십만 번의 힙 할당으로 번지면, p99 latency가 GC pause로 무너진다.

---

## 😱 잘못된 이해

### 오해 1: "포인터를 반환하면 무조건 힙이다"

반은 맞다. *반환된* 포인터는 escape한다. 하지만 함수가 inline되면 컴파일러가 사실상 같은 프레임으로 보고 스택에 둘 수 있다.

```go
//go:noinline
func leaks() *int {
    x := 42
    return &x // moved to heap
}

func keepsLocal() int {
    x := 42
    p := &x   // 포인터를 만들지만
    return *p // 즉시 역참조 후 값만 반환 → 스택
}
```

`-m -m` 출력:

```text
./main.go:3:6: cannot inline leaks: marked go:noinline
./main.go:5:2: x escapes to heap:
./main.go:5:2:   flow: ~r0 = &x:
./main.go:5:2:     from &x (address-of) at ./main.go:6:9
./main.go:5:2:     from return &x (return) at ./main.go:6:2
```

`-m -m`은 *왜* escape하는지 "flow"로 추적해준다.

### 오해 2: "interface로 받으면 안 escape한다"

오히려 반대다. 구체 타입을 `interface{}`에 담는 순간 **박싱(boxing)**이 발생하고, 박싱된 값은 거의 항상 힙으로 간다.

```go
func print(v any) {
    fmt.Println(v) // v escapes to heap
}

func main() {
    n := 42
    print(n) // n은 any로 박싱되며 escape
}
```

`fmt.Println`의 `...any` 인자는 슬라이스로 만들어지고, 그 슬라이스에 들어가는 각 원소가 인터페이스로 wrapping되며 힙 할당이 일어난다. `fmt.Println`이 핫패스라면 alloc/op가 줄줄 샌다.

### 오해 3: "슬라이스는 항상 힙이다"

**길이가 컴파일 타임에 결정되고 함수를 escape하지 않으면 스택**에 둔다. 다만 컴파일러는 슬라이스의 underlying array 크기가 너무 크면(현재 64KB 이상) 자동으로 힙으로 보낸다.

```go
func small() int {
    s := make([]int, 100) // 스택 (800 바이트)
    return s[0]
}

func big() int {
    s := make([]int, 100_000) // 힙 (너무 큼)
    return s[0]
}
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: 슬라이스 pre-allocation

```go
// Bad: append마다 재할당 가능, 결과 슬라이스가 escape
func collect(n int) []int {
    var out []int
    for i := 0; i < n; i++ {
        out = append(out, i*i)
    }
    return out
}

// Good: capacity를 미리 잡아 한 번만 할당
func collectPre(n int) []int {
    out := make([]int, 0, n) // 한 번의 할당
    for i := 0; i < n; i++ {
        out = append(out, i*i)
    }
    return out
}
```

### 패턴 2: sync.Pool로 재사용

```go
var bufPool = sync.Pool{
    New: func() any { return make([]byte, 0, 4096) },
}

func render(w io.Writer, data Data) error {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf[:0])
    buf = appendJSON(buf, data)
    _, err := w.Write(buf)
    return err
}
```

Pool은 GC 사이클마다 비워질 수 있다는 점만 인지하면, escape를 피할 수 없는 큰 버퍼에 효과적이다.

### 패턴 3: pointer receiver vs value receiver

값이 작으면 value receiver가 escape를 줄인다.

```go
type Point struct{ X, Y float64 } // 16 바이트

// 작은 값은 value receiver
func (p Point) Distance(q Point) float64 {
    dx, dy := p.X-q.X, p.Y-q.Y
    return math.Sqrt(dx*dx + dy*dy)
}
```

### 패턴 4: closure 캡처 피하기

```go
// Bad: x를 캡처하면 x가 힙으로 간다
func makeAdder(x int) func(int) int {
    return func(y int) int { return x + y } // x escapes
}

// Good: 함수 내부에서만 쓰면 스택
func useLocal() int {
    x := 10
    f := func(y int) int { return x + y } // x는 여전히 스택
    return f(5)
}
```

---

## 🔬 내부 동작 원리

Go 컴파일러의 escape 분석은 `cmd/compile/internal/escape/`에 있다. 핵심 패스는:

1. **build**: 함수 본문을 순회하며 모든 변수와 그 사이 흐름(flow)을 그래프 노드로 만든다. `&x`, `x.f`, slice indexing 등이 edge가 된다.
2. **walkAll → walkOne**: 각 sink(반환, 전역 변수, 큰 객체)에서 역방향으로 그래프를 따라가 도달 가능한 모든 노드를 "escapes to heap"으로 표시한다.
3. **finish**: 표시된 변수에 대해 `OAS` 노드를 `runtime.newobject` 호출로 lowering한다.

핵심은 **flow-insensitive, context-sensitive**라는 점이다. 같은 함수가 호출 컨텍스트별로 다른 escape 결정을 가질 수 있다(인라인된 경우). 하지만 분기별로 escape 여부가 달라지진 않는다 — 한 분기에서 escape하면 전체가 escape한다.

```text
함수 본문 AST
    │
    ▼
[escape graph 생성]
    │ (변수 노드 + 흐름 edge)
    ▼
[transitive closure]
    │ (heap sink로부터 역방향)
    ▼
[escape decision]
    │
    ▼
[IR lowering: newobject 삽입]
```

큰 객체(현재 `MaxStackVarSize` = 10MB) 또는 가변 크기 객체는 분석 결과와 무관하게 힙으로 간다(`cmd/compile/internal/ir/cfg.go`).

### Java HotSpot과의 차이

Java의 escape analysis는 JIT 시점에 일어나고, **scalar replacement**(객체를 필드 단위 스칼라로 풀어 레지스터에 두는 변환)까지 지원한다. Go는 컴파일 타임 정적 분석이고, 객체 자체를 스택 프레임에 배치한다. JIT가 없으니 런타임 profiling에 기반한 재최적화는 없지만, 그만큼 결정이 예측 가능하다.

### Rust와의 차이

Rust는 borrow checker로 *수명*을 타입 시스템 안에서 강제한다. escape하는 객체는 `Box`, `Rc`, `Arc` 같은 명시적 힙 컨테이너에 들어간다. Go는 이걸 컴파일러가 자동으로 해주는 대신, 프로그래머는 사후에 `-m`으로 확인해야 한다.

---

## 💻 실험으로 확인하기

```bash
# 기본 escape 정보
go build -gcflags='-m' ./...

# 자세한 이유까지
go build -gcflags='-m -m' ./...

# 인라이닝 정보 함께
go build -gcflags='-m=2 -l=4' ./...

# 특정 함수만
go build -gcflags='-m=2' ./pkg/foo 2>&1 | grep myFunc
```

예시 출력:

```text
./service.go:42:13: leaking param: req
./service.go:42:13:   flow: ~r0 = &{storage for req}:
./service.go:42:13:     from req (parameter) at ./service.go:42:13
./service.go:45:9: &User{...} escapes to heap:
./service.go:45:9:   flow: ~r0 = &{storage for &User{...}}:
./service.go:45:9:     from &User{...} (spill) at ./service.go:45:9
./service.go:45:9:     from return &User{...} (return) at ./service.go:46:2
```

용어 해독:

- `moved to heap: x` — 지역 변수 `x`가 힙으로 이동
- `&X escapes to heap` — 주소 표현식이 escape
- `leaking param: p` — 파라미터가 함수 외부로 새어 나감 (반환되거나 전역에 저장)
- `... does not escape` — 스택에 남음 (좋은 신호)

벤치마크와 결합:

```go
func BenchmarkNewUser(b *testing.B) {
    b.ReportAllocs()
    var sink *User
    for i := 0; i < b.N; i++ {
        sink = newUserPtr()
    }
    _ = sink
}
```

```bash
go test -bench=. -benchmem -gcflags='-m'
```

---

## 📊 측정

```go
type Big struct {
    Data [128]byte
    ID   int64
}

func valReturn() Big        { return Big{ID: 1} }
func ptrReturn() *Big       { return &Big{ID: 1} }
func ptrInterface() any     { return &Big{ID: 1} }
```

```text
BenchmarkVal-10           1000000000   0.51 ns/op    0 B/op   0 allocs/op
BenchmarkPtr-10            32000000   38.2  ns/op  144 B/op   1 allocs/op
BenchmarkPtrIface-10       28000000   42.7  ns/op  144 B/op   1 allocs/op
```

값 반환은 alloc이 0이다. 포인터를 반환하는 순간 alloc/op = 1로 점프한다. 인터페이스로 감싸도 박싱은 이미 포인터라 추가 할당은 없지만, type descriptor 조회 비용이 추가된다.

슬라이스 pre-allocation 효과:

```text
BenchmarkAppendNoPre-10     500000   2845 ns/op   8184 B/op   10 allocs/op
BenchmarkAppendPre-10      2000000    412 ns/op    896 B/op    1 allocs/op
```

length 100인 슬라이스 채우기에서 pre-allocation은 alloc을 1/10로 줄인다.

---

## 🤔 트레이드오프

| 측면 | Go | Java HotSpot | Rust |
|------|----|--------------|------|
| 분석 시점 | 컴파일 타임 (정적) | JIT (동적) | 컴파일 타임 (타입 시스템) |
| 정밀도 | 보수적, flow-insensitive | profiling 기반, scalar replacement | 정확, 명시적 lifetime |
| 예측 가능성 | 높음 (`-m`으로 확인) | 낮음 (JIT 결정에 의존) | 매우 높음 |
| 프로그래머 부담 | 사후 검증 | 거의 없음 | 사전 명시 |
| 인터페이스 박싱 | 거의 항상 힙 | scalar replacement로 회피 가능 | 불필요 (정적 dispatch) |

Go는 "컴파일러가 알아서 잘하는데, 결정을 *읽을 수 있다*"는 지점에 서 있다. JIT처럼 똑똑하진 않지만, 결과가 deterministic하고 `-m`으로 reproducible하게 디버깅된다.

---

## 📌 핵심 정리

- escape 분석은 컴파일 타임 정적 분석이고, `cmd/compile/internal/escape/`에 구현되어 있다.
- 포인터 반환, 인터페이스 박싱, 큰 객체, closure 캡처가 escape의 4대 원인이다.
- `-gcflags='-m -m'`은 *왜* escape하는지 flow를 보여준다 — 핫패스 코드는 반드시 확인.
- 슬라이스 pre-allocation, sync.Pool, value receiver, 인터페이스 회피로 alloc/op를 한 자릿수로 줄일 수 있다.
- Java JIT처럼 똑똑하진 않지만, Go의 분석은 deterministic하고 검증 가능하다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 함수에서 `s`는 스택일까 힙일까? 이유는?

```go
func f() int {
    s := make([]int, 8)
    for i := range s { s[i] = i }
    return s[3]
}
```

💡 **해설**: 스택. 슬라이스 헤더와 underlying array가 모두 `f` 안에서 escape하지 않고, 길이도 작다. `-m` 결과는 `make([]int, 8) does not escape`. 만약 `return s`로 바꾸면 즉시 힙으로 이동한다.

---

**Q2.** `fmt.Sprintf("%d", n)`이 `n int`임에도 alloc/op = 2를 보이는 이유는?

💡 **해설**: (1) `n`이 `any`로 박싱되며 1번 할당, (2) `Sprintf`가 결과 `string`을 빌드하기 위해 내부 buffer를 힙에 만들고 string으로 변환하며 1번 할당. 핫패스라면 `strconv.AppendInt`로 buffer를 직접 쓰면 alloc = 0이 된다.

---

**Q3.** value receiver와 pointer receiver를 같은 인터페이스에 섞어 쓰면 escape 패턴이 어떻게 달라지는가?

💡 **해설**: 인터페이스에 담는 순간 receiver가 무엇이든 박싱이 일어난다. 다만 pointer receiver는 원본 포인터를 인터페이스 word에 넣으면 되지만, value receiver는 인터페이스가 보유할 *복사본*을 위해 힙에 새 객체를 할당한다(2워드보다 크면). 즉 작은 값 receiver + 인터페이스는 의외로 추가 alloc을 유발한다.

---

<div align="center">

**[다음: 인라이닝 ➡️](./02-inlining.md)**

</div>
