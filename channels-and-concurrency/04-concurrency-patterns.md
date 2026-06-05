# 동시성 패턴 — 파이프라인, 팬아웃/팬인, 워커풀

> "패턴은 추상이 아니라 *고루틴 소유권과 종료 책임*에 대한 약속이다."

---

## 🎯 핵심 질문

1. 파이프라인 단계가 N개일 때, 누가 누구의 채널을 닫는 책임을 지는가?
2. 팬아웃에서 워커 K개가 결과를 하나의 채널로 합칠 때, 한 워커가 panic 하면 나머지는 어떻게 되는가?
3. `for v := range ch` 루프는 언제 끝나는가? 끝나지 않는 경우는 언제인가?
4. done 채널과 context.Context는 둘 다 취소를 표현한다. 같이 쓸 때 책임 분담은?
5. "고루틴은 가볍다"는 말이 *수만 개를 띄워도 된다*는 면허인가?

---

## 🔍 왜 이게 존재하는가

채널과 고루틴은 *원자*다. 실제 시스템을 만들려면 그것들을 조합하는 *문법*이 필요하다. Go 커뮤니티는 몇 가지 핵심 패턴을 결정화해왔다:

- **파이프라인**: 단계별 처리 (stage1 → stage2 → stage3)
- **팬아웃**: 한 채널의 일을 여러 워커가 나눠 함
- **팬인**: 여러 producer를 한 채널로 합침
- **워커 풀**: 고정된 K개 워커가 무한 작업 스트림 처리
- **취소 신호**: 어떤 일이 일어났을 때 *전체를 멈춤*

각 패턴의 핵심 위험은 같다: **고루틴 누수**. 채널 송신자가 영원히 sendq에 잠들거나, 수신자가 영원히 recvq에 잠드는 것.

```go
// 흔한 누수
func find(ids []int) int {
    results := make(chan int)
    for _, id := range ids {
        go func(id int) {
            results <- query(id) // 첫 송신자만 받아짐, 나머지는 영원히 잠듦
        }(id)
    }
    return <-results
}
```

---

## 😱 잘못된 이해

### Before 1: "고루틴은 가볍다 = 막 만들어도 된다"

8KB 초기 스택은 가볍지만, *명확한 종료 조건이 없는 고루틴은 무한히 자원을 쓴다*. 매 요청마다 고루틴을 띄우는 서버에서 종료를 처리하지 않으면 *모든 누수가 영구적*이다. 컴퓨터는 결국 OOM.

### Before 2: "팬인은 단순히 select다"

```go
// 잘못
func fanIn(a, b <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for {
            select {
            case v := <-a: out <- v
            case v := <-b: out <- v
            }
        }
    }()
    return out
}
```

문제: `a`나 `b`가 닫혔을 때 받기 case는 *영원히 즉시 가능*(제로값)하다. 결과적으로 무한 루프로 0을 out에 쏟아붓는다. `for { select }`는 *닫힘을 처리하지 않으면 위험*하다.

### Before 3: "워커 풀은 채널 하나로 충분"

```go
// 잘못 — 종료 신호 없음
func pool(jobs <-chan Job) {
    for i := 0; i < N; i++ {
        go func() {
            for j := range jobs { process(j) }
        }()
    }
    // 메인이 jobs를 닫지 않으면 워커가 영영 안 끝남
    // 메인이 닫아도 누가 워커 종료를 기다리는가?
}
```

워커풀에는 *최소 세 가지 채널/객체*가 필요하다: 작업 분배, 결과 수집, 종료 동기화(WaitGroup 또는 done 채널).

---

## ✨ 올바른 이해와 패턴

### 파이프라인 — 정석

```go
func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums { out <- n }
    }()
    return out
}

func sq(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in { out <- n * n }
    }()
    return out
}

func main() {
    for n := range sq(sq(gen(2, 3, 4))) {
        fmt.Println(n) // 16, 81, 256
    }
}
```

**규칙**:
1. **각 단계는 자기 출력 채널만 닫는다.** 입력 채널을 닫는 건 *이전 단계의 책임*.
2. **`for range`는 채널이 닫히면 자동 종료.** 이것이 단계들의 종료를 캐스케이드시키는 메커니즘.
3. **`defer close(out)`은 단계의 고루틴 종료와 채널 닫기를 한 곳에서 보장.**

### 팬아웃/팬인 (with done 채널)

```go
func fanOut(done <-chan struct{}, in <-chan int, n int) []<-chan int {
    workers := make([]<-chan int, n)
    for i := 0; i < n; i++ {
        out := make(chan int)
        workers[i] = out
        go func() {
            defer close(out)
            for v := range in {
                select {
                case out <- v * v:
                case <-done: return     // ★ 취소 우선
                }
            }
        }()
    }
    return workers
}

func fanIn(done <-chan struct{}, channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    wg.Add(len(channels))
    for _, ch := range channels {
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                select {
                case out <- v:
                case <-done: return
                }
            }
        }(ch)
    }
    go func() { wg.Wait(); close(out) }()
    return out
}
```

**핵심 트릭**: 모든 *송신* 동작도 `select { case out <- v: case <-done: return }`로 감싼다. 그렇지 않으면 호출자가 done을 닫아도 송신자가 sendq에서 잠들어 영원히 못 빠져나온다.

### 워커 풀

```go
type Job struct{ ID int; Data []byte }
type Result struct{ ID int; Out []byte; Err error }

func RunPool(ctx context.Context, jobs <-chan Job, workers int) <-chan Result {
    results := make(chan Result)
    var wg sync.WaitGroup
    wg.Add(workers)
    for i := 0; i < workers; i++ {
        go func(id int) {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done(): return
                case j, ok := <-jobs:
                    if !ok { return }
                    r := process(ctx, j)
                    select {
                    case results <- r:
                    case <-ctx.Done(): return
                    }
                }
            }
        }(i)
    }
    go func() { wg.Wait(); close(results) }()
    return results
}
```

### 다이어그램

```
파이프라인:
  gen ──> sq ──> sq ──> main
   │       │     │
   ▼       ▼     ▼
 close   close close   (각 단계 자기 출력만 닫음)

팬아웃/팬인:
                   ┌─→ worker1 ─┐
  source ─→ jobs ──┼─→ worker2 ─┼──> results ─→ sink
                   └─→ worker3 ─┘
                           ▲
                           │ done <-chan struct{}  (취소 신호)

워커 풀:
   jobs ──┐                              ┌──> results
          ├─→ W1 ─┐                      │
          ├─→ W2 ─┼──→ wg.Wait → close ──┘
          └─→ W3 ─┘
                  ↑ ctx.Done() — 모든 워커 종료
```

### `for range ch`의 정확한 의미

```go
for v := range ch { ... }
// 풀어서:
for {
    v, ok := <-ch
    if !ok { break }   // ← 채널이 닫혔고 buf가 비었을 때만 ok=false
    /* body */
}
```

따라서 range가 끝나려면 *누군가 채널을 닫아야 한다*. 닫는 사람이 없으면 range는 영원히 잠든다 — **range는 누수의 흔한 원천**.

---

## 🔬 내부 동작 원리

### 누수의 메커니즘

```go
// 누수 시나리오
func leaky() {
    ch := make(chan int)    // 언버퍼드
    go func() {
        ch <- 42            // 영원히 sendq에서 잠듦
    }()
    // 함수 반환, ch는 GC 대상이지만...
    // 잠든 고루틴이 ch를 참조 중이라 GC 안 됨
}
```

GC는 *도달 가능한 객체*를 살린다. sleeping 고루틴 G는 *런타임의 allg 리스트에 포함*되어 항상 도달 가능. G가 ch에 대한 sudog를 가지고 있으면 ch도 살아남는다. 결과: **고루틴 누수 = 메모리 누수 + 스케줄러 오버헤드**.

`runtime.NumGoroutine()`로 누수 감지:

```go
before := runtime.NumGoroutine()
doWork()
runtime.GC()
time.Sleep(10 * time.Millisecond)
after := runtime.NumGoroutine()
if after > before { fmt.Println("누수:", after-before, "개") }
```

### done 채널의 의미

`done <-chan struct{}`는 *broadcast cancellation*이다. `close(done)`은 모든 수신 대기자를 깨운다 — 정확히 1번 호출, N명 깨움. 이게 동작하는 이유는 `closechan`이 `c.recvq`의 *모든* sudog를 깨우기 때문이다.

`struct{}`를 쓰는 이유: 크기 0, 메모리 안 차지. 값을 보낼 일 없고 "신호" 의미만 있을 때 관용구.

### range vs select 변환

컴파일러는 `for v := range ch`를 위 의사 코드로 변환한다. 결국 매 반복 `chanrecv` 호출. select 안에서 channel range를 직접 못 쓰는 이유: select의 폴링 모델과 range의 반복 모델이 안 맞기 때문. 대신 다음 패턴:

```go
for {
    select {
    case v, ok := <-ch:
        if !ok { return }
        process(v)
    case <-done:
        return
    }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 누수 잡기

```go
package main

import (
    "context"
    "fmt"
    "runtime"
    "time"
)

func leaky(ctx context.Context) int {
    ch := make(chan int)
    for i := 0; i < 5; i++ {
        go func(i int) {
            time.Sleep(time.Duration(i*10) * time.Millisecond)
            ch <- i                            // ★ ctx 무시 — 누수 원천
        }(i)
    }
    select {
    case v := <-ch: return v
    case <-ctx.Done(): return -1
    }
}

func fixed(ctx context.Context) int {
    ch := make(chan int, 5)                    // ★ 버퍼로 송신자 탈출구 보장
    for i := 0; i < 5; i++ {
        go func(i int) {
            time.Sleep(time.Duration(i*10) * time.Millisecond)
            select {
            case ch <- i:
            case <-ctx.Done():                 // ★ 또는 취소로 종료
            }
        }(i)
    }
    select {
    case v := <-ch: return v
    case <-ctx.Done(): return -1
    }
}

func main() {
    for i := 0; i < 1000; i++ {
        ctx, cancel := context.WithTimeout(context.Background(), 5*time.Millisecond)
        leaky(ctx)
        // fixed(ctx)
        cancel()
    }
    time.Sleep(50 * time.Millisecond)
    runtime.GC()
    fmt.Println("Goroutines:", runtime.NumGoroutine())  // leaky: 수천 / fixed: ~2
}
```

### 실험 2: 파이프라인 종료 캐스케이드

```go
func main() {
    nums := gen(1, 2, 3, 4, 5)
    squared := sq(nums)
    for v := range squared { fmt.Println(v) }
    // gen이 끝나면 nums를 close
    // sq의 for range가 종료 → defer close(out)
    // main의 for range가 종료
}
```

### 실험 3: 워커 풀 + 취소

```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    jobs := make(chan Job, 100)
    results := RunPool(ctx, jobs, 4)

    go func() {
        defer close(jobs)
        for i := 0; i < 1000; i++ { jobs <- Job{ID: i} }
    }()

    go func() {
        time.Sleep(50 * time.Millisecond)
        cancel()   // 절반쯤에서 취소
    }()

    count := 0
    for r := range results { count++; _ = r }
    fmt.Println("처리됨:", count) // 1000보다 작음
}
```

---

## 📊 측정

워커 K로 1M 작업 처리 (작업당 ~10μs 가짜 CPU):

| 워커 수 | 총 시간 | CPU 활용 |
|--------|---------|---------|
| 1 | 10.2 s | 100% (1코어) |
| 4 | 2.6 s | ~400% |
| 8 | 1.4 s | ~750% |
| 16 | 1.3 s | ~800% (8코어 머신에서 saturation) |
| 64 | 1.4 s | 컨텍스트 스위치 비용 증가 |
| 1024 | 1.7 s | 스케줄러 부담 명확 |

핵심: **워커 수는 코어 수 근처가 최적, CPU 바운드 작업이라면**. I/O 바운드면 더 많이 띄울 수 있다 (대부분 시간 sleep).

누수 감지:

```bash
go test -race ./...
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

`pprof`의 `goroutine` 프로파일은 *현재 살아있는 고루틴의 스택*을 보여준다. `chan send`나 `chan receive`에 멈춘 고루틴이 시간에 따라 증가하면 누수.

---

## 🤔 트레이드오프

| 모델 | 패턴 표현 | Go와의 차이 |
|------|---------|-----------|
| Rust + Tokio | `tokio::spawn`, `mpsc::channel`, `select!` | 비슷한 패턴, 컴파일러가 누수에 더 엄격. Drop 시 자동 정리. |
| Erlang/OTP | supervisor 트리, gen_server | 누수는 supervisor가 *재시작*으로 해결. Go는 코드로 직접. |
| Akka (JVM) | Actor + materializer | DSL이 풍부, 학습 곡선 가파름. Go는 raw하지만 명시적. |
| Java | ExecutorService, Future | 객체지향 풀 추상. 채널 의미는 약함. |
| C++ stdexec | sender/receiver | 표준 라이브러리에서 코루틴 + 표현 트리. 복잡도 높음. |

Go의 철학: **언어 레벨에선 채널/고루틴/select 셋만 주고, 패턴은 사용자가 합성**. 깔끔하지만 *누수와 종료 책임은 개발자에게 떠넘김*. supervisor 같은 안전망 없음. `errgroup` 같은 표준 라이브러리 확장이 이 빈틈을 메운다.

---

## 📌 핵심 정리

- **고루틴 소유권**: 누가 만들고, 누가 종료를 기다리고, 누가 관련 채널을 닫는지 명시.
- **누수 = 메모리 + 스케줄러 부담**. 단위 테스트에서 `NumGoroutine()`로 회귀 감지 가능.
- **파이프라인 규칙**: 각 단계는 자기 출력만 닫고, `defer close`로 마무리.
- **팬아웃/팬인**: 모든 송신 동작도 done/ctx로 감싸 송신자 누수 방지.
- **워커 풀**: 작업 채널 + 결과 채널 + WaitGroup + 컨텍스트, 네 가지 모두 보통 필요.
- **`for range ch`는 누가 close 하지 않으면 영원히 안 끝남.**
- **`chan struct{}` + `close()`는 무료의 1-N broadcast.**

---

## 🤔 생각해볼 문제

**Q1.** 파이프라인 중간 단계가 panic 하면 어떻게 되는가? 우아하게 처리하려면?

💡 *해설*: 그 단계의 고루틴이 죽고, `defer close(out)`가 실행돼 출력 채널이 닫힌다. 그러면 다음 단계의 `for range`가 종료되며 캐스케이드. 그러나 *이전 단계*는 자신이 송신 중이던 작업이 영영 처리되지 않음을 모름 — 출력 채널은 살아있고 다음 단계가 받지 않으므로 송신에서 잠들 수 있다. 해결: (1) panic 시 호출자에게 알리는 errgroup 패턴 사용, (2) 모든 송신을 `select { case out <- v: case <-ctx.Done(): return }`로 감쌈, (3) 단계 시작 시 `defer recoverPanic(ctx)`로 잡고 cancel 호출.

**Q2.** 다음 두 팬인 구현 중 어느 것이 더 나은가?

```go
// A) goroutine + select 무한 루프
go func() { for { select { case v := <-a: out <- v; case v := <-b: out <- v } } }()
// B) goroutine 두 개 + WaitGroup
go func() { for v := range a { out <- v }; wg.Done() }()
go func() { for v := range b { out <- v }; wg.Done() }()
go func() { wg.Wait(); close(out) }()
```

💡 *해설*: B가 압도적으로 낫다. A는 (1) `a` 또는 `b`가 닫히면 그 case가 영원히 즉시 가능한 상태가 돼 0으로 폭주, (2) 둘 다 닫혔을 때 종료 메커니즘이 없음, (3) `out`을 닫을 자연스러운 시점이 없음. B는 각 입력에 대해 독립 고루틴이 종료를 처리하고, `WaitGroup`이 *모든* 입력 종료를 기다린 뒤 `out`을 닫는다 — 다운스트림의 `for range out`이 자연스럽게 끝난다.

**Q3.** "고루틴은 가볍다"는 명제의 정량적 한계는? 10만 개, 100만 개, 1000만 개를 띄울 수 있는가?

💡 *해설*: 초기 스택 ~8KB이므로 100만 개 = 8GB(이론적), 실제는 스택이 동적 확장되어 더 늘 수 있다. 10만은 보통 무리 없음, 100만은 가능하지만 GC와 스케줄러 부담 명확, 1000만은 일반적으로 위험 — 메모리뿐 아니라 모든 G의 스택 스캔 비용. 또한 **수가 아니라 *블로킹 패턴이 중요***: I/O 대기 100만 개는 OK지만 동시에 활성 100만 개는 컨텍스트 스위치만으로 CPU를 잡아먹는다. 진짜 한계는 "고루틴 = OS 스레드 대체"가 아니라 "고루틴 = 작업 단위"로 보고 *워커풀로 동시 활성 수를 제한*해야 한다는 점.

---

<div align="center">

**[⬅️ 이전: select 동작](./03-select-mechanics.md)** | **[다음: context와 취소 ➡️](./05-context-and-cancellation.md)**

</div>
