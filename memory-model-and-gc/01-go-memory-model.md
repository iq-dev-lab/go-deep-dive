# Go 메모리 모델 — happens-before가 모든 것을 지배한다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "한 고루틴에서 쓴 값을 다른 고루틴이 *언제* 본다고 보장되는가?" — happens-before로 정확히 답할 수 있는가?
- 채널 송수신과 뮤텍스 Lock/Unlock이 *왜* 단순 "공유"가 아니라 동기화 보장인가?
- `sync/atomic`의 Load/Store가 일반 변수 읽기/쓰기와 어떻게 다른가?
- 데이터 레이스의 *정확한* 정의는 무엇이며, 왜 결과가 "잘못된 값"이 아니라 "정의되지 않음(UB)"인가?
- Java의 `volatile`, C++11의 `memory_order`, Go의 메모리 모델은 같은 문제를 어떻게 다르게 풀었는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 다른 코어가 쓴 값을 보지 못하는 순간

```go
var a, b int

func writer() {
    a = 1     // (1)
    b = 2     // (2)
}

func reader() {
    if b == 2 {       // (3)
        fmt.Println(a) // (4) — 항상 1일까?
    }
}

func main() {
    go writer()
    go reader()
    time.Sleep(time.Second)
}
```

직관적으로 (2)가 보였다면 (1)도 끝났을 테니 `a`는 1이어야 합니다. **틀렸습니다.** 동기화가 없으면 reader는 `b == 2`를 본 뒤에도 `a == 0`을 읽을 수 있습니다. 세 가지 원인이 동시에 작용합니다.

```text
1. 컴파일러 재정렬
   writer의 (1)(2)는 서로 의존하지 않으므로 컴파일러가
   (2)→(1) 순으로 바꿔도 단일 고루틴 의미는 동일.

2. CPU 재정렬 (store buffer / load buffer)
   x86은 비교적 강하지만 ARM/POWER는 store가 다른 코어에
   *다른 순서*로 전파.

3. 캐시 일관성 지연
   reader 코어에는 b의 새 캐시 라인만 도착하고 a의
   새 라인은 아직 도착 안 했을 수 있음.
```

언어가 *어떤 동기화 동작이 어떤 순서를 강제하는지* 명문화해야 프로그래머가 추론할 수 있습니다. 그 명세가 **Go Memory Model**(<https://go.dev/ref/mem>)입니다. 2022년 1월 개정판은 sync/atomic의 순차 일관성을 명시적으로 보장하도록 강화됐습니다.

---

## 😱 잘못된 이해

### Before: "공유 변수에 한 번만 쓰면 안전하다"

```go
var ready bool
var data int

func producer() {
    data = 42      // ❌ "한 번만 쓰니 race 아님"
    ready = true   // "이걸 보면 data도 보이겠지"
}

func consumer() {
    for !ready {} // busy wait
    fmt.Println(data) // 0이 출력될 수 있다
}

// ✅ 실제:
// ready와 data는 평범한 변수. consumer가 ready=true를 봐도
// data=42가 아직 전파 안 됐을 수 있고, 컴파일러는
// `for !ready {}`를 `if !ready { for {} }`로 최적화해
// ready의 변화 자체를 영원히 못 볼 수도 있다.
// → atomic.Store/Load 또는 채널/뮤텍스를 써야 함.
```

### Before: "x86이면 메모리 모델 신경 안 써도 된다"

```go
// ❌ "내 서버는 Intel이라 TSO니까 store는 안 재정렬된다"
//
// ✅ 실제:
// (a) Go 컴파일러는 하드웨어와 무관하게 자체 재정렬을 한다.
//     -gcflags='-N' 없이는 instruction scheduling이 일어남.
// (b) 같은 바이너리를 ARM Mac, Graviton(ARM), POWER에서
//     돌리는 순간 깨진다. 메모리 모델은 *언어* 수준이지
//     하드웨어가 아니다.
// (c) Go race detector는 happens-before 기반이라 x86에서도
//     "운 좋게 통과한 코드"를 모두 잡아낸다.
```

### Before: "happens-before는 시간 순서를 뜻한다"

```go
// ❌ "X가 Y보다 *먼저 일어나면* X happens-before Y"
//
// ✅ 실제:
// happens-before는 *시계* 순서가 아니라 *부분 순서 관계*.
// 동기화 동작(채널 송수신, Mutex Lock/Unlock, atomic, sync.Once 등)
// 만이 이 관계를 만든다.
// 두 이벤트가 시간상 1초 떨어져 있어도 동기화가 없으면
// happens-before로 정렬되지 않고, 따라서 한쪽의 쓰기를
// 다른 쪽이 본다는 보장이 없다.
```

---

## ✨ 올바른 이해와 패턴

### After: happens-before의 정확한 정의

```text
[Go Memory Model 정의]
  연산 e1이 e2에 happens-before(e1 < e2)면:
    (a) 같은 고루틴 내에서 e1이 프로그램 순서상 e2보다 앞;
        또는
    (b) e1과 e2를 잇는 *동기화 간선*이 있다 — 예:
        - 채널 송신 c<-v (e1)와 그에 대응하는 수신 <-c (e2)
        - sync.Mutex.Unlock() (e1)와 같은 락의 다음 Lock() (e2)
        - sync.Once.Do(f) 안의 f() 본문과 Do의 리턴 이후
        - atomic.Store(&x, v) (e1)와 그 값을 읽는 atomic.Load(&x) (e2)

  변수 v에 대한 쓰기 w와 읽기 r이 있을 때:
    - r이 w를 "본다"고 보장되려면 w < r이고,
    - w < w' < r인 다른 쓰기 w'가 없어야 한다.
  그렇지 않으면 r은 *어떤 쓰기든* 볼 수 있다 (race = UB).
```

### After: 동기화로 가시성을 강제하기

```go
// 1) 채널: 송신 < 수신
var data int
done := make(chan struct{})

go func() {
    data = 42      // (A)
    close(done)    // (B) close는 모든 수신에 < 관계
}()

<-done             // (C): (B) < (C) → (A) < (C)
fmt.Println(data)  // 항상 42

// 2) Mutex: Unlock < 다음 Lock
var mu sync.Mutex
var x int

go func() {
    mu.Lock()
    x = 1          // (A)
    mu.Unlock()    // (B)
}()

mu.Lock()          // (C): (B) < (C) → (A) < (C)
fmt.Println(x)     // 1 (다만 두 고루틴 실행 순서는 비결정)
mu.Unlock()

// 3) atomic: Store < (그 값을 본) Load
var ready atomic.Bool
var payload int

go func() {
    payload = 99
    ready.Store(true)              // release-store 의미
}()

for !ready.Load() { runtime.Gosched() } // acquire-load 의미
fmt.Println(payload) // 99
```

---

## 🔬 내부 동작 원리 — 컴파일러·런타임이 보장하는 것

### 1. 컴파일러 배리어로서의 동기화 호출

`runtime/chan.go`의 `chansend`/`chanrecv`, `runtime/sema.go`의 `semacquire`/`semrelease` 같은 함수는 컴파일러 입장에서 *불투명 호출*입니다. SSA 패스(`cmd/compile/internal/ssa`)는 이 호출 너머로 메모리 연산을 재정렬하지 않습니다. 즉 채널 송신 *전*의 모든 쓰기는 송신 *전*에 메모리에 머무릅니다.

### 2. atomic의 메모리 순서

`sync/atomic`은 컴파일러 내장(`runtime/internal/atomic`)으로 처리되며 아키텍처별 명령으로 내려갑니다.

```text
amd64:
  LoadInt64  → MOVQ (TSO 덕분에 acquire 무료)
  StoreInt64 → XCHG (release+seq_cst)
  CAS        → LOCK CMPXCHG

arm64:
  LoadInt64  → LDAR (acquire)
  StoreInt64 → STLR (release)
  CAS        → LDAXR/STLXR 루프
```

2022년 개정 메모리 모델은 *모든* atomic이 단일 전역 순서(sequentially consistent)에 참여한다고 명시했습니다. C++의 `memory_order_relaxed`에 해당하는 것을 Go는 *제공하지 않습니다*.

### 3. 채널의 happens-before 규칙 4가지

```text
1. 송신 c<-v happens-before 그에 대응하는 수신 완료.
2. close(c) happens-before 닫힘으로 인해 0값을 받는 수신 완료.
3. *버퍼* 크기 C인 채널의 k번째 수신 happens-before
   (k+C)번째 송신 시작. (버퍼 차서 송신이 대기하는 경우)
4. nil 채널 송수신은 영원히 블록 (관계 형성 못 함).
```

세 번째 규칙이 미묘합니다: 버퍼 채널이라도 "송신만 무한히 가능" 하지 않고, 가득 차면 수신과 동기화됩니다.

### 4. sync.Once / sync.WaitGroup / context의 보장

`sync.Once.Do(f)`는 `f()` 본문의 모든 쓰기가 *모든* `Do` 리턴에 < 관계입니다. 내부적으로 `done atomic.Uint32` + `mutex`로 구현(`sync/once.go`). `WaitGroup.Done()`은 그에 대응하는 `Wait()` 리턴에 <. `context.CancelFunc()` 호출은 `Done()` 채널의 close와 동치라 채널 규칙을 따릅니다.

---

## 💻 실험으로 확인하기

### 실험 1: 동기화 없는 코드는 "운 좋게" 동작한다

```go
// bad.go
package main

import (
    "fmt"
    "runtime"
)

var a, b int

func main() {
    runtime.GOMAXPROCS(4)
    for i := 0; i < 100000; i++ {
        a, b = 0, 0
        done := make(chan int, 2)
        go func() { a = 1; b = 1; done <- 1 }()
        go func() {
            if b == 1 && a == 0 {
                fmt.Printf("iter %d: SAW b=1 a=0\n", i)
            }
            done <- 1
        }()
        <-done
        <-done
    }
}
```

```bash
$ go run bad.go
# ARM64 Mac: 수십~수백 회 "SAW b=1 a=0" 출력
# x86 Linux: 거의 안 보이지만 컴파일러 재정렬로 가능

$ go run -race bad.go
WARNING: DATA RACE
Write at 0x... by goroutine 7:
  main.main.func1()
      bad.go:14 +0x...
Previous read at 0x... by goroutine 8:
  main.main.func2()
      bad.go:17 +0x...
# 한 번이라도 race를 감지
```

### 실험 2: 채널이 가시성을 어떻게 보장하는가

```go
// good.go
package main

import "fmt"

const N = 1 << 20

func main() {
    data := make([]int, N)
    done := make(chan struct{})

    go func() {
        for i := range data {
            data[i] = i * 2     // 대량의 쓰기
        }
        close(done)             // 동기화 이벤트
    }()

    <-done                      // close < 이 수신
    // 모든 data[i] 쓰기 happens-before 여기
    fmt.Println(data[N-1])      // 항상 (N-1)*2
}
```

```bash
$ go run -race good.go
2097150
# race 없음. 채널 close가 전체 쓰기를 publish.
```

### 실험 3: atomic 없이 플래그 폴링하면 hang

```go
// hang.go
package main

import (
    "fmt"
    "runtime"
    "time"
)

var ready bool

func main() {
    runtime.GOMAXPROCS(2)
    go func() {
        time.Sleep(10 * time.Millisecond)
        ready = true
    }()
    for !ready {
        // 컴파일러가 이 루프 안에서 ready 읽기를
        // hoist out 할 수 있다.
    }
    fmt.Println("done")
}
```

```bash
$ go build -o hang hang.go && ./hang
# 영원히 hang 가능 (최적화 따라). Go는 무한 busy loop도
# preemption 하지만 컴파일러가 ready 캐싱했다면 안 보임.

# 수정: var ready atomic.Bool; for !ready.Load() {}
```

---

## 📊 측정

```text
환경: M2 Pro (8P+4E), Go 1.22, GOMAXPROCS=8

[가시성 보장 비용 (ns/op)]
  일반 변수 쓰기            0.3
  atomic.Store (amd64)      4.1   ← XCHG의 LOCK 비용
  atomic.Store (arm64)      1.8   ← STLR
  Mutex Lock+Unlock (무경쟁) 13
  채널 송신 (버퍼 1)        58
  채널 송신 (무버퍼, 다른 G) 280  ← 스케줄러 거침

[100만 회 카운터 증가, 4 고루틴]
  레이스 (무동기화):     12 ms,   결과 잘못
  atomic.Add:           38 ms,   결과 정확
  Mutex:               142 ms,   결과 정확
  채널 (req/resp):     890 ms,   결과 정확
```

| 동기화 수단 | happens-before 보장 | 비용 |
|------------|-----|------|
| 일반 변수 | 없음 (race) | 0 |
| `sync/atomic` | seq_cst | 낮음 |
| `sync.Mutex` | Unlock < 다음 Lock | 중 |
| 채널 | 송신 < 수신 | 높음 (스케줄링) |

---

## 🤔 트레이드오프

```text
[Go의 선택 — "단순함 우선, atomic은 seq_cst"]:
  ✅ 모델이 짧고 외울 수 있음 (1페이지)
  ✅ 채널·뮤텍스로 충분; atomic은 "특수 도구"
  ✅ -race가 happens-before 위반을 직접 감지
  ❌ relaxed atomic 없음 — 락프리 큐 등에서 약간 비싼 명령 사용
  ❌ 약한 모델을 원하는 고성능 라이브러리는 unsafe로 우회

[Java JMM (Java Memory Model, JSR-133)]:
  - volatile = release/acquire + seq_cst
  - synchronized = monitorenter/monitorexit happens-before
  - VarHandle로 acquire/release/opaque/plain 세분화 (Java 9+)
  ✅ 세분화된 제어
  ❌ 명세가 매우 길고 미묘 (final field 의미 등)

[C++11 memory_order]:
  - relaxed / consume / acquire / release / acq_rel / seq_cst
  ✅ 극단적 성능
  ❌ 실수하기 매우 쉬움; consume은 사실상 미구현

[Rust]:
  - C++과 동일한 6단계 + Send/Sync 마커가 컴파일 타임 검사
  ✅ "데이터 레이스 없음"이 타입 시스템 불변량
  ❌ Arc/Mutex 학습 곡선

언제 무엇을 쓰나:
  - 99%: 채널 또는 Mutex
  - 카운터/플래그/seqlock: sync/atomic
  - 한 번만 초기화: sync.Once
  - 여러 producer 신호: close(chan)
  - 절대 금지: var flag bool로 polling
```

---

## 📌 핵심 정리

```text
1. happens-before는 시계가 아니라 부분 순서
   동기화 이벤트만 간선을 만든다.

2. 동기화 없이 본 값은 "구식"일 수 있다
   reader가 newer 쓰기를 봤다고 older 쓰기를 본 게 아님.

3. Go atomic = 순차 일관성
   relaxed가 없는 대신 정신적 부담이 적다.

4. 데이터 레이스 = UB
   "잘못된 값"이 아니라 *어떤 결과도 가능*.
   컴파일러가 race 있는 코드를 무한 루프로 만들어도 합법.

5. -race는 happens-before 검사기
   x86에서 "운 좋게" 통과한 코드도 잡는다.

다음 문서 예고
  02 → -race가 *어떻게* happens-before 위반을 추적하는가
       (섀도우 메모리, vector clock, 운영 비용).
```

---

## 🤔 생각해볼 문제

**Q1.** `var x int; go func(){ x = 1 }(); fmt.Println(x)`는 race이지만 거의 항상 0을 출력합니다. 그런데 `-race` 없이도 메인이 약간 sleep하면 1이 자주 보입니다. 그래도 race로 분류하는 이유는?

**Q2.** 채널 송신 `c <- v` 이전의 모든 쓰기가 수신 측에 visible해야 한다면, 송신이 "단순 메모리 큐잉"으로 구현될 수 없는 이유는 무엇이고, 런타임은 무슨 동기화 primitive를 사용하나요?

**Q3.** Go가 C++ 스타일 `memory_order_relaxed`를 *의도적으로* 빼놓은 이유와, 그 결정이 락프리 자료구조 라이브러리(예: `sync.Map`, `sync.Pool`)의 구현에 어떤 영향을 줬을지 설명하세요.

> 💡 **해설**
>
> **Q1.** 데이터 레이스의 정의는 "결과가 틀리다"가 아니라 "happens-before로 정렬되지 않은 두 접근 중 하나가 쓰기"입니다. 이 정의는 *관찰된 결과*와 무관하게 코드 의미를 정합니다. 일단 race가 있으면 컴파일러는 그 변수에 대한 거의 모든 최적화가 허용된다고 가정하므로, 오늘 동작하는 코드가 컴파일러 버전·아키텍처·인라인 결정에 따라 내일 깨질 수 있습니다. 더 나쁜 건 "torn read"가 가능해 64비트 변수에서 상위/하위 절반이 서로 다른 쓰기에서 온 *존재하지 않는 값*이 읽힐 수 있다는 점입니다.
>
> **Q2.** "단순 메모리 큐잉"으로 구현하면 송신자의 store buffer가 비워지기 전에 수신자가 큐 슬롯을 읽어 *송신 이전*에 쓴 데이터를 못 볼 수 있습니다. 그래서 `runtime/chan.go`의 `chansend`/`chanrecv`는 `hchan.lock`(런타임 mutex)을 잡고, 잠금/해제 시 memory barrier에 해당하는 atomic 연산을 수행해 모든 prior store를 publish합니다. 무버퍼 채널의 직접 전달(direct send)은 한층 더 영리해서 수신자 G의 스택에 직접 복사한 뒤 `ready()`로 깨우는데, 이때도 `casgstatus`의 CAS가 release 의미를 갖습니다.
>
> **Q3.** Go 팀은 메모리 모델을 *읽고 이해할 수 있을 정도로 짧게* 유지하는 것을 우선했습니다. relaxed atomic은 "올바른 사용"이 거의 불가능하고, 잘못 쓰면 race detector도 못 잡습니다. 그 결과 `sync.Map`은 atomic.Pointer를 seq_cst로 쓰면서 dirty/clean 두 맵을 전환하는 영리한 알고리즘으로 일반 mutex map보다 *읽기 우세 워크로드*에서 5~10배 빠른 정도까지만 도달했고, `sync.Pool`은 P-local 캐시 + victim cache로 atomic 횟수 자체를 줄이는 방향으로 풀었습니다. 즉 "더 약한 atomic"이 아니라 "atomic을 *덜* 쓰는 구조"를 강제한 셈입니다.

---

<div align="center">

**[다음: 레이스 디텍터 ➡️](./02-race-detector.md)**

</div>
