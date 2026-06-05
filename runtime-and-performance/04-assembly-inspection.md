# 어셈블리 관찰 — Plan 9 스타일과 BCE의 흔적

## 🎯 핵심 질문

1. `go tool compile -S`로 생성된 어셈블리는 어떻게 읽는가? Plan 9 문법은 AT&T/Intel과 무엇이 다른가?
2. **bounds check elimination(BCE)**이 일어났는지 어떻게 확인하는가? BCE를 *유도하는* 패턴은?
3. `//go:noescape`, `//go:nosplit`, `//go:nointerface` 같은 directive는 어떤 코드 변환을 일으키는가?
4. Go assembler로 직접 함수를 작성할 때, ABI(SP, FP, args)를 어떻게 다루는가?
5. Go의 generated code는 GCC -O2, rustc -O3, Java JIT C2와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

벤치마크 숫자만 보면 "왜" 빠른지/느린지 알 수 없다. 같은 ns/op라도 generated code가 다르면 다음 변경에서 성능이 무너질 수 있다. 어셈블리를 직접 보면:

- 의도한 인라인이 실제로 일어났는지
- 바운드 체크가 제거됐는지(BCE)
- 컴파일러가 SIMD를 못 쓰는 게 *왜*인지
- 실수로 함수 호출이 끼어들었는지

```go
package main

func sum(s []int) int {
    total := 0
    for i := 0; i < len(s); i++ {
        total += s[i]
    }
    return total
}
```

```bash
go tool compile -S -N -l main.go > main.s  # -N -l: 최적화 끄기 (가독성)
go tool compile -S main.go > main_opt.s    # 최적화 on
```

최적화된 출력에서 `CALL runtime.panicIndex`가 *없으면* BCE 성공. 있으면 매 iteration마다 비교 명령이 들어간다.

---

## 😱 잘못된 이해

### 오해 1: "Go 어셈블리는 AT&T 또는 Intel 문법이다"

둘 다 아니다. Go는 **Plan 9 assembler 문법**을 쓴다. AT&T와 비슷하지만 명령어 suffix(`MOVQ` vs `movq`), 레지스터 표기(`AX` vs `%rax`), 메모리 주소 표기(`8(SP)` vs `8(%rsp)`)가 모두 다르다.

```text
AT&T:    movq 8(%rsp), %rax
Intel:   mov  rax, [rsp+8]
Plan 9:  MOVQ 8(SP), AX
```

또한 Plan 9에는 **pseudo-register**가 있다:

- `SP` (pseudo) — 함수 프레임 기준 stack pointer
- `SP` (실제) — 하드웨어 SP (혼란 주의)
- `FP` — 인자 접근용 frame pointer
- `SB` — static base (전역 심볼)
- `PC` — program counter

### 오해 2: "Go 컴파일러는 SIMD를 안 쓴다"

쓴다, 하지만 매우 제한적이다. `crypto`, `bytes`, `internal/bytealg` 등에서 hand-written assembly로 AVX2/SSE를 활용. 일반 Go 코드는 SSA 백엔드가 단순 vectorization만 지원. SIMD가 필요하면 `golang.org/x/sys/cpu`로 feature detection 후 직접 어셈블리 작성하는 게 표준 패턴.

### 오해 3: "`//go:noescape`는 escape를 막아준다"

엄밀히는 escape 정보를 *거짓말*하는 directive다. assembly로 작성된 함수의 인자가 escape하지 않는다고 컴파일러에 **선언**할 때만 쓴다. Go 코드에 붙이면 컴파일러가 무시하거나 에러. 잘못 쓰면 dangling pointer로 crash.

---

## ✨ 올바른 이해와 패턴

### BCE 유도 패턴

```go
// Bad: 매 인덱싱마다 bounds check
func sumBad(s []int) int {
    total := 0
    for i := 0; i < 8; i++ {
        total += s[i] // CALL runtime.panicIndex (조건부)
    }
    return total
}

// Good: 컴파일러가 len(s) >= 8을 확인하고 BCE 적용
func sumGood(s []int) int {
    _ = s[7] // hoist bounds check
    total := 0
    for i := 0; i < 8; i++ {
        total += s[i] // BCE
    }
    return total
}

// Best: range는 BCE 적용 + 단순한 코드
func sumRange(s []int) int {
    total := 0
    for _, x := range s {
        total += x
    }
    return total
}
```

### 컴파일러 directive 모음

```go
//go:noinline          // 인라인 금지
//go:nosplit           // stack growth check 생략 (runtime 내부)
//go:noescape          // assembly 함수 인자가 escape 안 함을 선언
//go:linkname x y      // 심볼 이름을 다른 패키지에 매핑 (unsafe)
//go:nointerface       // 인터페이스 method set 제외
//go:notinheap         // heap 할당 금지 타입 (runtime 전용)
//go:uintptrescapes    // uintptr 인자가 사실은 포인터임을 알림
```

### Assembly 함수의 기본 구조

```text
// func add(a, b int64) int64
TEXT ·add(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX     // 첫 번째 인자
    MOVQ b+8(FP), BX     // 두 번째 인자
    ADDQ BX, AX
    MOVQ AX, ret+16(FP)  // 반환값
    RET
```

- `·add` — `·`는 패키지 prefix 자리 (현재 패키지)
- `(SB)` — static base (전역 함수)
- `NOSPLIT` — stack split check 생략 (작은 leaf 함수)
- `$0-24` — local frame size 0, 인자+반환 총 크기 24바이트
- `a+0(FP)` — FP 기준 offset 0의 인자 `a`

---

## 🔬 내부 동작 원리

### 컴파일러 파이프라인과 출력 위치

```text
parse → typecheck → escape → inline → walk
                                          │
                                          ▼
                                     [SSA build]
                                          │
                                          ▼
                                  [SSA optimization passes]
                                          │
                                          ▼
                                     [SSA → arch-specific]
                                          │
                                          ▼
                                    [register allocation]
                                          │
                                          ▼
                                       [emit]
                                          │
                                          ▼
                                  object file (.o)
```

`go tool compile -S`는 emit 단계의 출력을 텍스트로 덤프한다. `GOSSAFUNC=funcName go build` 하면 각 SSA 패스의 IR을 HTML로 시각화 — 어떤 패스에서 BCE가 일어났는지 추적 가능.

### BCE 알고리즘 (`cmd/compile/internal/ssa/prove.go`)

`prove` 패스가 SSA의 each block 진입 시 fact set(known relations)을 유지한다. `i < len(s)` 같은 비교가 control flow에서 증명되면 그 block 안의 모든 `s[i]` 인덱싱에서 bounds check를 elide. `_ = s[len(s)-1]`은 명시적으로 `len(s) > 0` fact를 추가해 BCE를 유도하는 패턴이다.

### Plan 9 자가 격리 이유

Plan 9 문법은 *아키텍처 독립적인 의사 어셈블리*에 가깝다. Go assembler는 이걸 받아서 아키텍처별 실제 machine code로 lowering한다. 같은 `MOVQ AX, BX`가 amd64에선 `mov rbx, rax`로, arm64에선 다른 명령으로 번역된다. 이게 Go runtime이 13개 아키텍처를 어셈블리 한 벌로 지원하는 비결.

### 함수 호출 ABI (Go 1.17+ register ABI)

Go 1.16까지 모든 인자는 stack으로 전달됐다. 1.17부터 amd64에서 **레지스터 기반 ABI**(`ABIInternal`)로 전환:

- 정수/포인터 인자: AX, BX, CX, DI, SI, R8, R9, R10, R11 (9개)
- 부동소수: X0~X14 (15개)
- 반환값도 동일 레지스터 재사용

기존 어셈블리 코드는 `ABI0`(stack-based)로 유지되며 `·funcname(SB)`로 호출 시 컴파일러가 thunk를 자동 생성.

### Java/Rust와의 비교

| 항목 | Go | Java C2 | Rust (LLVM) |
|------|----|----|----|
| SIMD auto-vectorize | 거의 없음 | 제한적 (SuperWord) | LLVM auto-vec |
| BCE | prove 패스 | profile + range check | LLVM ScalarEvolution |
| 인라인 후 추가 최적화 | 제한적 | 많음 (escape, LICM, deopt) | 많음 (LICM, GVN, vect) |
| 어셈블리 작성 | Plan 9 | JNI/Project Panama | inline asm, FFI |
| 디버깅 가독성 | 매우 좋음 (-S 한 줄) | 어려움 (JIT 동적) | LLVM IR 단계 필요 |

Go의 generated code는 GCC -O2보다 단순하지만, 읽고 추론하기 쉽다.

---

## 💻 실험으로 확인하기

### 어셈블리 보기

```bash
# 최적화된 어셈블리
go tool compile -S main.go

# 최적화 끄기 (디버깅용)
go tool compile -S -N -l main.go

# 특정 함수만
go tool compile -S main.go | awk '/^"".add /,/^$/'

# objdump 방식
go build -o app main.go
go tool objdump -s '^main.sum$' app
```

### BCE 확인

```bash
go build -gcflags='-d=ssa/check_bce/debug=1' ./...
```

출력:

```text
./main.go:8:13: Found IsInBounds  ← BCE 실패 (체크 남음)
./main.go:15:13: Found IsInBounds eliminated
```

### SSA 시각화

```bash
GOSSAFUNC=sum go build main.go
# 같은 디렉토리에 ssa.html 생성, 브라우저로 열면 각 패스별 IR
```

브라우저에서 `prove` 패스를 클릭해 어떤 fact로 BCE가 됐는지 추적.

### 실전 예시: 슬라이스 합

```go
func SumA(s []int64) int64 {
    var sum int64
    for i := 0; i < len(s); i++ {
        sum += s[i]
    }
    return sum
}
```

```text
TEXT main.SumA(SB), ABIInternal, $0-24
    XORL    DX, DX              ; sum = 0
    XORL    CX, CX              ; i = 0
    TESTQ   BX, BX              ; len(s) == 0?
    JLE     end
loop:
    MOVQ    (AX)(CX*8), SI      ; SI = s[i]  ← bounds check 없음
    ADDQ    SI, DX              ; sum += SI
    INCQ    CX
    CMPQ    CX, BX
    JLT     loop
end:
    MOVQ    DX, AX
    RET
```

`CALL runtime.panicIndex`가 없으므로 BCE 성공. `(AX)(CX*8)`는 base + index*8 주소 모드.

### 어셈블리로 작성한 함수

`add_amd64.s`:

```text
#include "textflag.h"

// func addAsm(a, b int64) int64
TEXT ·addAsm(SB), NOSPLIT, $0-24
    MOVQ a+0(FP), AX
    ADDQ b+8(FP), AX
    MOVQ AX, ret+16(FP)
    RET
```

`add.go`:

```go
package main

func addAsm(a, b int64) int64 // assembly 구현
```

---

## 📊 측정

### BCE 효과

```go
func WithBCE(s []int) int {
    _ = s[7]
    total := 0
    for i := 0; i < 8; i++ { total += s[i] }
    return total
}

func WithoutBCE(s []int, n int) int { // n이 변수라 컴파일러가 알 수 없음
    total := 0
    for i := 0; i < n; i++ { total += s[i] }
    return total
}
```

```text
BenchmarkWithBCE-10        500000000   2.31 ns/op   0 B/op   0 allocs/op
BenchmarkWithoutBCE-10     200000000   5.94 ns/op   0 B/op   0 allocs/op
```

bounds check 8회가 제거되어 약 2.5배 차이.

### SIMD를 활용한 hand-asm vs Go 컴파일러

`bytes.Equal` (assembly with AVX2) vs naive Go loop:

```text
BenchmarkBytesEqual-10       64MB/s   ← Go loop
BenchmarkBytesEqualAsm-10    18GB/s   ← AVX2 hand-asm
```

표준 라이브러리는 hand-written assembly로 대량 비교를 가속한다.

### Register ABI 효과 (1.17 vs 1.16)

```text
// Go 1.16 (stack ABI)
BenchmarkSmallFunc-10        8.4 ns/op

// Go 1.17 (register ABI)
BenchmarkSmallFunc-10        5.1 ns/op   (≈40% 감소)
```

---

## 🤔 트레이드오프

| 측면 | Go assembler | C inline asm | Rust inline asm |
|------|-------------|-------------|---------------|
| 휴대성 | Plan 9 추상화 → 아키텍처 간 변환 | 아키텍처별 분기 | Rust 2021부터 표준 |
| 통합 | `.s` 파일 + 같은 패키지 | 함수 안 inline | 함수 안 inline |
| 안전성 | escape는 직접 선언 | 컴파일러가 검증 X | input/output 제약 명시 |
| 디버깅 | objdump, -S | gdb 단계별 | LLVM IR |
| GC 협력 | GC 메타데이터(`PCDATA`, `FUNCDATA`) 필요 | 해당 없음 | 해당 없음 |

**Go assembly의 특수한 부담:** GC가 stack을 정확히 unwind하려면 어셈블리 함수도 PCDATA/FUNCDATA pseudo-op으로 frame 정보를 제공해야 한다. 잘못 쓰면 GC가 살아있는 포인터를 놓치거나 잘못 stack을 따라간다.

---

## 📌 핵심 정리

- Go는 Plan 9 assembler 문법 — AT&T/Intel과 다르며 아키텍처 독립적 추상화.
- `go tool compile -S`로 실제 generated code 확인. `GOSSAFUNC=`로 SSA 패스별 IR 시각화.
- BCE는 `prove` 패스가 수행 — `_ = s[n-1]` 패턴이나 range로 유도.
- `//go:noescape`, `//go:nosplit`은 assembly 함수에 한정. Go 코드에 잘못 붙이지 말 것.
- Go 1.17+ register ABI(amd64)로 함수 호출 비용 약 40% 감소.
- SIMD는 표준 라이브러리에서 hand-asm으로 제공 — 일반 Go 코드는 auto-vectorize 없음.
- BCE 실패 한 줄이 핫루프에서 2~3배 차이를 만든다 — `-d=ssa/check_bce/debug=1`로 검증.

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 함수의 generated assembly 차이를 예측하라.

```go
func A(s []int) int { return s[0] + s[1] + s[2] }
func B(s []int) int { _ = s[2]; return s[0] + s[1] + s[2] }
```

💡 **해설**: 둘 다 BCE된다. A에서도 컴파일러가 `s[2]` 인덱싱 전에 `len(s) > 2` fact를 establish한 뒤 그 fact로 `s[0]`, `s[1]`도 안전하다고 추론. 하지만 컴파일러 버전이 낮거나 더 복잡한 흐름에서는 명시적 `_ = s[2]` hoist가 BCE를 보장해준다. 1.17+에서는 A도 동일하게 BCE.

---

**Q2.** `//go:nosplit` 함수가 stack overflow를 일으킬 수 있는 이유는?

💡 **해설**: Go 함수 프롤로그는 `morestack` 호출로 stack을 grow한다. `nosplit`은 이 prologue check를 생략하므로, 함수가 사용하는 frame이 *현재 stack red zone*(약 800바이트)을 초과하면 stack corruption. runtime 내부의 작은 leaf 함수나 signal handler처럼 grow 자체가 불가능한 컨텍스트에서만 사용. 일반 코드에서는 절대 X.

---

**Q3.** Go 1.17 register ABI 도입 후 기존 assembly 코드는 왜 *깨지지 않았는가*?

💡 **해설**: 컴파일러가 기존 `.s` 파일을 `ABI0`로 마킹하고, Go 1.17+로 작성된 caller(`ABIInternal`)에서 호출할 때 ABI 어댑터 thunk를 자동 삽입한다. 어댑터가 register에서 stack으로 인자를 옮겨주므로 기존 코드는 그대로 동작한다. 단 thunk 오버헤드가 있으므로 핫패스 assembly는 `ABIInternal`로 다시 작성하는 게 이상적.

---

<div align="center">

**[⬅️ 이전: pprof 프로파일링](./03-pprof-profiling.md)** | **[다음: 흔한 성능 함정 ➡️](./05-common-perf-traps.md)**

</div>
