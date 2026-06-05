# 인라이닝 — budget 80과 mid-stack inlining

## 🎯 핵심 질문

1. Go 컴파일러는 어떤 함수를 인라인하는가? *비용 모델*은 어떻게 동작하는가?
2. budget 80이라는 숫자는 어디서 왔고, 어떤 노드가 얼마의 비용을 갖는가?
3. `//go:inline`/`//go:noinline` 힌트는 언제, 왜 쓰는가?
4. defer, recover, range over func, closure 캡처는 왜 인라인을 막는가?
5. mid-stack inlining(Go 1.10+)은 무엇이고, Java JIT의 inlining과 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

함수 호출은 공짜가 아니다. 프롤로그/에필로그, 인자 복사, 스택 프레임 셋업, 리턴 점프. 핫루프 안에서 작은 함수를 부르면 호출 오버헤드가 본문 비용보다 클 수 있다. 더 나쁜 건, 호출이 끼어들면 컴파일러가 다른 최적화(escape 분석, BCE, 상수 폴딩)를 가로지를 수 없다는 점이다.

인라이닝은 호출을 callee 본문으로 *대체*해 이 모든 걸 푼다.

```go
func square(x int) int { return x * x }

func sumSquares(n int) int {
    total := 0
    for i := 1; i <= n; i++ {
        total += square(i) // ← 인라인되면 total += i*i
    }
    return total
}
```

인라인된 후의 결과는 컴파일러가 boundless 루프로 보고 SIMD 비슷한 unrolling이나 상수 폴딩을 적용할 수 있는 형태가 된다. 인라인되지 않으면 매 반복마다 호출/리턴 cycle을 낭비한다.

하지만 모든 걸 인라인하면 바이너리 크기가 폭발하고 instruction cache를 깨먹는다. Go는 **비용 기반(budget-based)** 휴리스틱으로 이걸 조절한다.

---

## 😱 잘못된 이해

### 오해 1: "작은 함수는 다 인라인된다"

작아도 안 되는 게 있다. defer, recover, select, type assertion 안의 type switch가 들어가면 비용이 폭증하거나 아예 금지된다.

```go
func openAndRead(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close() // 이거 하나로 인라인 불가 (Go 1.13까지)
    return io.ReadAll(f)
}
```

Go 1.14에서 open-coded defer가 도입되며 *간단한* defer는 인라인 가능 영역에 들어왔지만, 여전히 동적 defer(`go defer`, 조건부 defer)는 인라인을 막는다.

### 오해 2: "인라인하면 항상 빨라진다"

호출 사이트가 많아지면 코드 크기가 증가하고, instruction cache miss로 오히려 느려질 수 있다. PGO(profile-guided optimization, Go 1.21+)는 이 trade-off를 프로파일로 해결한다.

### 오해 3: "`//go:inline`이 있으면 강제로 인라인된다"

**Go에는 `//go:inline` directive가 없다.** 존재하는 건 `//go:noinline`뿐이다. 강제 인라인 힌트는 없고, 컴파일러 비용 모델에 맞춰 함수를 작게 만들어야 한다. (Go 1.20+에는 PGO 기반의 "hot" 마킹이 있어 budget을 늘려준다.)

---

## ✨ 올바른 이해와 패턴

### 비용 모델 핵심

`cmd/compile/internal/inline/inl.go`의 `hairyVisitor`가 함수 본문을 순회하며 **hairyness(복잡도) 점수**를 계산한다. budget은 기본 **80**.

대표 비용:
- 일반 노드(연산자, 변수 참조, literal): 1
- 함수 호출(`OCALLFUNC`, `OCALLMETH`, `OCALLINTER`): **57**
- 인라인 가능한 callee를 호출: 가산되지 않고 callee 본문이 평탄화되어 재계산
- `panic`, `recover`: 매우 큼(사실상 차단)
- `for ... range` 등 control flow: 본문 + 약간의 추가

함수 본문 점수 ≤ 80이면 인라인 후보. 호출 사이트에서도 callee의 점수가 caller budget에 영향을 준다.

```go
// 비용 ≈ 4 → 인라인됨
func add(a, b int) int { return a + b }

// 비용 ≈ 60+ → 인라인 불가
func fancyAdd(a, b int) int {
    defer func() { recover() }() // recover만으로 차단
    return a + b
}
```

### `//go:noinline` 쓸 때

벤치마크 대조군을 만들거나, 인라인 후 stack trace가 사라져서 디버깅이 어려울 때.

```go
//go:noinline
func benchTarget(x int) int { return x*x + 1 }
```

### mid-stack inlining

Go 1.10부터 함수가 *다른 함수를 호출하더라도* 그 호출이 인라인 가능하면 caller도 인라인 후보가 된다. 이전엔 callee에 어떤 호출이라도 있으면 caller가 인라인되지 않았다.

```go
// 1.9까지: bar가 호출을 포함하므로 인라인 안 됨
// 1.10+: add가 인라인 가능 → bar도 인라인 가능
func add(a, b int) int { return a + b }
func bar(x int) int   { return add(x, 1) }
func use()            { fmt.Println(bar(5)) }
```

### 패턴: 핫패스 함수를 작게 유지

```go
// Bad: 비용 ≈ 90, 인라인 안 됨
func getOr(m map[string]int, k string, def int) int {
    if v, ok := m[k]; ok {
        if v < 0 { return def }
        return v
    }
    return def
}

// Good: 비용 ≈ 30, 인라인됨
func getOrSimple(m map[string]int, k string, def int) int {
    if v, ok := m[k]; ok {
        return v
    }
    return def
}
```

---

## 🔬 내부 동작 원리

### 인라이닝 파이프라인

```text
parsing
   │
   ▼
typecheck
   │
   ▼
[InlineCalls 패스]
   │
   ├─ ① 각 함수에 대해 CanInline 결정 (hairyVisitor 점수)
   │       └─ 인라인 가능 노드는 inline body로 export 마킹
   │
   ├─ ② 호출 사이트별로 InlineCall 적용
   │       └─ callee body를 SSA 노드 트리에 평탄화
   │       └─ 인자 binding, 지역변수 renaming
   │
   └─ ③ mid-stack inlining: 인라인된 함수 안의 호출도 재귀적으로 검토
   │
   ▼
SSA generation
```

### `hairyVisitor` 핵심 (cmd/compile/internal/inline/inlheur)

각 노드에서 `v.budget -= cost(node)`를 수행하다 budget < 0이 되면 즉시 중단하고 "too complex" 표시. 또한 다음 노드를 만나면 hard reject:

- `ODEFER` (Go 1.14 이전엔 무조건, 이후엔 open-coded 가능 시만 ok)
- `ORECOVER`
- `OSELECT`, `OTYPESW`(일부)
- 재귀 호출(self-recursion)
- `go` 문(고루틴 시작)

### PGO와의 상호작용 (Go 1.21+)

`go build -pgo=cpu.pprof`는 프로파일에서 hot한 호출 사이트를 식별하고, 해당 callee의 budget을 **2000**까지 확장한다. 평소엔 인라인되지 않을 큰 함수도 hot path에선 인라인.

### Java JIT inlining과 비교

| 측면 | Go | Java HotSpot C2 |
|------|----|----|
| 시점 | 컴파일 타임 | JIT (warmup 후) |
| 정보 | 정적 AST | runtime profile (counter, type) |
| 가상 호출 | 인터페이스는 인라인 어려움 | profile 기반 monomorphic/bimorphic inline |
| budget | 80 (PGO 시 2000) | MaxInlineSize=35 byte, FreqInlineSize=325 |
| 재컴파일 | 없음 | deoptimize 후 재컴파일 가능 |

Go는 한 번 결정하면 끝. Java는 가상 호출도 profile로 풀어내지만 warmup이 필요하다.

### Rust/LLVM과 비교

Rust는 LLVM의 `inlinehint`, `alwaysinline`, `noinline` 속성을 통해 더 세밀한 제어가 가능하다. `#[inline]`, `#[inline(always)]`이 정확히 그 매핑. Go는 인라인 *유도* 힌트가 없는 대신, 컴파일이 빠르고 결과가 예측 가능하다.

---

## 💻 실험으로 확인하기

```bash
# 인라인 가능 여부 + 이유
go build -gcflags='-m' ./...

# 더 자세히 (인라이닝 비용까지)
go build -gcflags='-m=2' ./...

# 디버그 트레이싱
go build -gcflags='-d=inl' ./...

# 인라이닝 끄기 (벤치마크 대조용)
go build -gcflags='-l' ./...

# 인라이닝을 더 강하게 (실험용; 안정성 보장 X)
go build -gcflags='-l=4' ./...
```

샘플 출력:

```text
./calc.go:5:6: can inline add with cost 4 as: func(int, int) int { return a + b }
./calc.go:8:6: cannot inline fancyAdd: function too complex: cost 145 exceeds budget 80
./calc.go:12:6: can inline use with cost 65 as: func() { ... }
./calc.go:13:14: inlining call to add
```

`-m=2`로 보면 각 함수의 정확한 비용과 "어떤 노드가 비쌌는지"를 보여준다.

### 벤치마크 코드

```go
//go:noinline
func addNoInline(a, b int) int { return a + b }

func addInline(a, b int) int { return a + b }

func BenchmarkInline(b *testing.B) {
    sum := 0
    for i := 0; i < b.N; i++ { sum += addInline(i, 1) }
    _ = sum
}

func BenchmarkNoInline(b *testing.B) {
    sum := 0
    for i := 0; i < b.N; i++ { sum += addNoInline(i, 1) }
    _ = sum
}
```

---

## 📊 측정

```text
BenchmarkInline-10        1000000000   0.51 ns/op   0 B/op   0 allocs/op
BenchmarkNoInline-10       400000000   3.12 ns/op   0 B/op   0 allocs/op
```

작은 함수 한 번 호출에 약 **2.6 ns/op** 추가. 핫루프에서 10억 번이면 2.6초 차이.

defer 비용 변화 (Go 1.13 vs 1.14+, 같은 함수):

```text
// Go 1.13
BenchmarkDeferUnlock-10    10000000   45.2 ns/op

// Go 1.14+ (open-coded defer)
BenchmarkDeferUnlock-10    50000000    8.7 ns/op
```

PGO 효과 (Go 1.21):

```text
// Without PGO
BenchmarkHotPath-10        10000000   210 ns/op

// With PGO (hot callee inlined despite budget)
BenchmarkHotPath-10        15000000   135 ns/op
```

---

## 🤔 트레이드오프

**인라이닝의 비용:**

1. 바이너리 크기 증가 → instruction cache miss
2. 스택 트레이스에 함수 이름이 안 보이거나 위치가 뭉개짐 → 디버깅 난이도 ↑
3. 컴파일 시간 증가

**Go 1.21 PGO는 trade-off를 데이터로 해결:**

```bash
# 1단계: profile 수집
go build -o app .
./app & curl http://localhost:6060/debug/pprof/profile > cpu.pprof

# 2단계: PGO로 재빌드
go build -pgo=cpu.pprof -o app-pgo .
```

핫패스만 budget 확장 → 코드 크기 폭증 없이 핫패스만 인라인.

**언어 비교:**

| 항목 | Go | Java | Rust |
|------|----|----|----|
| 강제 인라인 | 없음 | `@ForceInline` (HotSpot) | `#[inline(always)]` |
| PGO 통합 | 1.21+ 표준 | 항상 (JIT profile) | LLVM PGO 옵션 |
| 가상 dispatch 인라인 | 어려움 | 가능 (CHA, profile) | trait object는 어려움 |
| 결과 예측 | 매우 높음 | 낮음 (JVM 상태 의존) | 중간 (LLVM 휴리스틱) |

---

## 📌 핵심 정리

- Go 인라이닝은 **budget 80** 정적 비용 모델 기반. `cmd/compile/internal/inline/inl.go`.
- 일반 호출은 57 비용, 핫패스 함수는 호출 1~2개 이내로 유지.
- defer, recover, select, type switch는 인라인을 차단하거나 비용을 폭증시킨다.
- Go 1.14+ open-coded defer로 단순 defer는 인라인 영역 진입.
- Go 1.10+ mid-stack inlining으로 호출 체인 전체가 인라인 후보.
- 강제 인라인 힌트는 없다 — 코드를 작게 쓰거나 PGO(1.21+)로 budget을 확장.
- `-gcflags='-m=2'`로 정확한 비용과 거부 이유 확인.

---

## 🤔 생각해볼 문제

**Q1.** 다음 함수의 비용을 예측하고, 인라인되는지 판단하라.

```go
func process(items []int) int {
    sum := 0
    for _, x := range items {
        sum += x * x
    }
    return sum
}
```

💡 **해설**: range 루프(약 7), 곱셈/덧셈(각 1), 인덱싱 + bounds check(약 3). 총 비용 ≈ 25~30, budget 이내라 인라인된다. 단 caller에서 `items`가 큰 슬라이스라면 인라인된 후의 코드는 동일하므로 런타임 비용은 같다 — 차이는 *호출 오버헤드*뿐.

---

**Q2.** 핫패스 함수에 `defer mu.Unlock()`을 쓰면 Go 1.13과 1.14에서 성능이 어떻게 다른가?

💡 **해설**: Go 1.13까지 `defer`는 무조건 `runtime.deferproc`/`deferreturn`을 거쳐 매 호출 약 30~40ns 오버헤드 + 인라인 차단. 1.14의 open-coded defer는 defer가 ≤ 8개이고 루프 안에 있지 않으면 컴파일러가 직접 호출 사이트에 inlined cleanup으로 펼친다. 오버헤드는 약 1~2ns로 감소.

---

**Q3.** 인터페이스 메서드 호출은 왜 거의 인라인되지 않는가? PGO는 이 한계를 어떻게 푸는가?

💡 **해설**: 인터페이스 호출은 `itab.fun[0]`을 통한 indirect call이라 callee가 컴파일 타임에 결정되지 않는다. 정적 분석으로는 어떤 구체 타입인지 알 수 없으므로 인라인 불가. PGO는 프로파일에서 특정 호출 사이트가 어떤 구체 타입을 받는지 통계를 보고, 1.21부터 "devirtualization"으로 hot type 한두 개에 대해 직접 호출로 변환한 뒤 인라인까지 시도한다.

---

<div align="center">

**[⬅️ 이전: escape 분석](./01-escape-analysis.md)** | **[다음: pprof 프로파일링 ➡️](./03-pprof-profiling.md)**

</div>
