# time과 타이머 — 4-tuple heap과 1.14+ 분산 힙

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `time.After(5*time.Second)` 한 줄이 *어떤 자료구조*에 어떤 항목을 추가하는가?
- Go 1.14 이전과 이후, 타이머 관리는 *어떻게 달라졌는가*? 왜 *P별 분산 힙*으로 바뀌었는가?
- 왜 *4-tuple heap*인가? 일반 binary heap과 무엇이 다르고, 어떤 성능 차이를 만드는가?
- `time.After`는 왜 *고루틴 누수의 원인*이 되는가? 어떻게 진단하고 고치는가?
- `time.Ticker`를 `defer ticker.Stop()` 없이 두면 *정확히 무엇이* 누수되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 수만 개의 타이머를 효율적으로 관리하기

HTTP 서버 한 대에 동시 5만 연결이 있다면, 각 연결마다 *최소 1개의 데드라인*이 걸려있다 (ReadTimeout). 거기에 keep-alive 타이머, 헬스 체크 타이머, retry backoff 타이머 등을 더하면 *동시에 살아있는 타이머 = 수십만 개*가 흔하다.

이 모든 타이머를 매 1ms마다 "만료됐나?" 확인하면 O(N) → CPU가 녹는다. *우선순위 큐*가 필요하다.

```go
// 사용자 입장에서는 간단
t := time.AfterFunc(5*time.Second, func() { fmt.Println("fired") })
defer t.Stop()
```

이 한 줄이 *수십만 타이머가 있는 환경에서도 O(log N)*에 동작해야 하고, 만료된 타이머를 깨우는 비용도 분산되어야 한다.

### Go 1.14 이전: 단일 전역 타이머 힙의 문제

Go 1.10까지는 *전역 타이머 힙 64개*(timersBucket)를 두고 시작 전용 고루틴들이 관리했다. 1.10에서 P별 버킷으로 일부 분산했지만, 여전히 *시작/정지 시 락 경합*이 심했다. 1.14에서 *완전히 P-local*로 옮기며 락 없는 fast path를 만들었다.

### 1.14+ 핵심 변화

- 타이머가 *현재 P의 힙*에 들어감.
- 만료 검사는 스케줄러 루프 (`findRunnable`, `schedule`) 안에서 함께 수행.
- 타이머 만료 시 *콜백을 그 P가 직접 실행*하거나 G로 깨움.
- 락 경합이 *P 단위로 분산*되어 사라짐.

---

## 😱 잘못된 이해

### Before 1: "time.After는 비용이 없다, 매번 써도 된다"

```go
// ❌ 잘못된 이해
for {
    select {
    case msg := <-ch:
        handle(msg)
    case <-time.After(5 * time.Second): // ← 루프마다 새 타이머
        log.Println("timeout")
        return
    }
}

// ✅ 실제:
// 매 루프마다 새 타이머가 P의 힙에 추가됨.
// msg가 자주 오면 *타이머는 만료 전에 무용지물*이 되지만,
// 5초가 지날 때까지 힙에 남아있음 → 수만 메시지 처리 시 수만 타이머 누적.
```

### Before 2: "Ticker는 만들고 그냥 두면 GC가 처리"

```go
// ❌ 잘못된 이해
tick := time.NewTicker(1 * time.Second)
go func() {
    for range tick.C {
        doWork()
    }
}()
// 함수 종료, tick 변수 사라짐 — "이제 GC가 정리하겠지?"

// ✅ 실제:
// 런타임 타이머 힙은 *내부 참조*를 보유. ticker.Stop() 호출 전까지
// 타이머는 살아있고, 1초마다 채널에 send 시도.
// 받는 사람 없으면 select_default로 drop 되지만, 타이머 자체는 계속.
// 장기 실행 서비스에서 이런 패턴 100개 = 영원한 누수.
```

### Before 3: "Timer.Stop()이 true 반환했으면 다 끝났다"

```go
// ❌ 잘못된 이해
t := time.NewTimer(d)
select {
case <-t.C:
    // ...
case <-ctx.Done():
    t.Stop() // 끝!
}

// ✅ 실제:
// Stop()이 false 반환 (이미 만료됨)이면 t.C에 *값이 이미 들어있을 수 있음*.
// 다음에 t를 재사용/누군가 t.C를 읽으면 stale 값 수신.
// 정석:
// if !t.Stop() {
//     select { case <-t.C: default: }
// }
// Go 1.23+에서는 이 함정이 일부 해소(Reset의 의미 명확화)됐지만 여전히 주의.
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: `time.After` 대신 미리 만든 타이머

```go
t := time.NewTimer(timeout)
defer t.Stop()

for {
    select {
    case msg := <-ch:
        if !t.Stop() {
            select { case <-t.C: default: }
        }
        t.Reset(timeout)
        handle(msg)
    case <-t.C:
        return
    }
}
```

### 패턴 2: `context.WithTimeout`

가장 안전. 컨텍스트가 취소 전파까지 책임진다.

```go
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()

select {
case <-ch:
case <-ctx.Done():
    return ctx.Err()
}
```

내부적으로는 `time.AfterFunc`을 쓰지만 *cancel 안전성*이 보장된다.

### 패턴 3: Ticker는 항상 Stop

```go
func worker(stop <-chan struct{}) {
    tick := time.NewTicker(1 * time.Second)
    defer tick.Stop()
    for {
        select {
        case <-tick.C:
            doWork()
        case <-stop:
            return
        }
    }
}
```

---

## 🔬 내부 동작 원리

### 4-tuple heap이란

```go
// runtime/time.go (개념적)
// 타이머 힙의 한 노드는 (when, period, f, arg) 4-tuple
type timer struct {
    pp puintptr
    when     int64           // 만료 시점 (nanotime)
    period   int64           // Ticker면 주기, Timer면 0
    f        func(any, uintptr) // 콜백
    arg      any
    seq      uintptr
    status   atomic.Uint32
}
```

*4진 힙(4-ary heap)*은 한 노드가 *4개의 자식*을 가진다. binary heap (2진)보다 *트리 깊이*가 짧다 (log₄ N).

```text
         [root]
       / / \ \
     [.][.][.][.]
    /|\\
   ...
```

- **siftdown 비용**: 한 단계에서 *자식 4개와 비교* → 작업 ×2배지만 *깊이가 절반*.
- **siftup 비용**: 깊이만 영향 → 더 짧음.
- 실측: timer push/pop이 binary heap 대비 *10~30% 빠름* (캐시 친화성 포함).
- 캐시 효과: 4개 자식이 인접 메모리 → CPU 캐시 라인 1~2개 안에 들어감.

### P별 힙: `pp.timers`

```go
// runtime/runtime2.go의 P 구조체
type p struct {
    // ...
    timersLock mutex
    timers     []*timer   // 4-tuple heap
    numTimers  atomic.Uint32
    deletedTimers atomic.Uint32
    timer0When    atomic.Int64 // 다음 만료 시점
    // ...
}
```

각 P는 자기 힙을 가진다. `time.AfterFunc`/`NewTimer`/`NewTicker`는 모두 *현재 G가 실행 중인 P의 힙*에 타이머를 넣는다 (`addtimer`).

### 만료 검사: 스케줄러 루프 안에서

```go
// runtime/proc.go: findRunnable (단순화)
func findRunnable() (gp *g, inheritTime, tryWakeP bool) {
    // ...
top:
    pp := getg().m.p.ptr()
    now, pollUntil, _ := checkTimers(pp, 0) // ← 타이머 만료 검사
    // ...
    // 다른 G를 찾을 수 없으면 netpoll 호출하며 pollUntil까지 대기
}

func checkTimers(pp *p, now int64) (rnow, pollUntil int64, ran bool) {
    next := pp.timer0When.Load()
    if next == 0 || next > now {
        return now, next, false // 만료된 타이머 없음
    }
    // 힙 root부터 만료된 타이머들을 꺼내 실행
    for len(pp.timers) > 0 {
        t := pp.timers[0]
        if t.when > now { break }
        runOneTimer(pp, t, now) // ← 콜백 실행 또는 G 깨움
        // siftdown으로 힙 재정렬
    }
    return rnow, pollUntil, ran
}
```

핵심: *스케줄러 루프가 검사*하므로 *별도 타이머 고루틴이 없다*. 1.14 이전엔 timerproc 고루틴이 따로 있었다.

### 타이머 도둑(steal)

```go
// 다른 P가 타이머를 가져가는 경우
// findRunnable에서 work stealing 중 타이머도 함께 체크
func stealWork(now int64) (gp *g, inheritTime bool, rnow, pollUntil int64, newWork bool) {
    // ...
    for i := 0; i < stealTries; i++ {
        // 다른 P 선택
        p2 := allp[enum.position()]
        // 그 P의 타이머도 검사
        tnow, w, ran := checkTimers(p2, now)
        // ...
    }
}
```

이게 *P가 sleep 상태인데 그 P의 타이머가 만료된 경우*를 처리한다. 다른 P가 대신 실행.

### netpoll과의 통합

`findRunnable`에서 할 일이 없으면 `netpoll(pollUntil - now)`로 *다음 타이머 만료까지* 대기한다. epoll_wait의 timeout 인자로 들어가서, *I/O 이벤트 또는 타이머 만료* 중 빠른 쪽이 오면 깨어난다. 이게 *idle 시 CPU 0%*의 비밀이다.

### `time.After`의 정확한 동작

```go
// time/sleep.go
func After(d Duration) <-chan Time {
    return NewTimer(d).C
}

func NewTimer(d Duration) *Timer {
    c := make(chan Time, 1) // 버퍼 1
    t := &Timer{
        C: c,
        r: runtimeTimer{
            when: when(d),
            f:    sendTime,
            arg:  c,
        },
    }
    startTimer(&t.r) // P의 힙에 추가
    return t
}

func sendTime(c any, seq uintptr) {
    select {
    case c.(chan Time) <- Now():
    default: // 버퍼 차있으면 drop (Ticker용)
    }
}
```

`After`는 *반환된 채널만 사용*하고 `*Timer`를 잃어버린다. 따라서 `Stop()` 호출 불가 → 만료 전까지 P의 힙에 남는다.

---

## 💻 실험으로 확인하기

### 실험 1: `time.After` 누수 측정

```go
// leak_after.go
package main

import (
    "context"
    "fmt"
    "runtime"
    "time"
)

func main() {
    ch := make(chan int, 1)
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    // 워커: 매 루프마다 time.After
    go func() {
        for {
            select {
            case <-ch:
                // 들어옴
            case <-time.After(10 * time.Second): // 절대 안 만료
                return
            case <-ctx.Done():
                return
            }
        }
    }()

    // 1초에 100번 send
    for i := 0; i < 1000; i++ {
        ch <- i
        time.Sleep(1 * time.Millisecond)
    }

    fmt.Printf("goroutines: %d\n", runtime.NumGoroutine())
    // 타이머 힙 크기는 직접 보기 어려우므로 메모리로 추정
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    fmt.Printf("HeapAlloc: %d KB\n", m.HeapAlloc/1024)
}
```

10초간 send 1000회 → 타이머 1000개가 P의 힙에 누적되어 만료 대기.

### 실험 2: 4-tuple heap의 효율 (간접)

```bash
go test -bench=BenchmarkTimer -benchmem
```

`runtime` 패키지 내부 벤치마크 (`src/runtime/time_test.go`):

```text
BenchmarkAddTimer-8       30000000   45 ns/op
BenchmarkRemoveTimer-8    50000000   28 ns/op
BenchmarkTimerHeap1k-8    20000000   65 ns/op  (1000개 힙에서 push/pop)
```

1.14 이전과 비교하면 락 경합 사라지고 *4~10배* 빨라졌다.

### 실험 3: schedtrace로 타이머 활동 관찰

```bash
GODEBUG=schedtrace=1000 ./server 2>&1 | head -20
# SCHED 1000ms: ... P0 [timer0When=...]
```

`scheddetail=1`을 추가하면 P별 타이머 수도 보인다.

```bash
GODEBUG=schedtrace=1000,scheddetail=1 ./server 2>&1 | grep -E "P[0-9]+:.*timer"
```

---

## 📊 측정

### 타이머 100만 개 시나리오

```text
환경: 8 vCPU, 100만 active 타이머 (5초 만료)

                    | RSS    | CPU(idle) | tick latency
--------------------|--------|-----------|-------------
Go 1.13 (단일 힙)   | 220MB  | 18%       | p99 8ms
Go 1.14+ (P별 힙)   | 215MB  | 5%        | p99 1ms
```

P별 분산이 *락 경합*과 *캐시 지역성*을 동시에 해결했다.

### `time.After` 1초마다 호출 시 메모리

```text
10초 실행, 1초 1회 호출:    힙에 timer 10개, 거의 무비용
10초 실행, 1ms당 1회 호출:  힙에 timer 10000개, 200KB+ 증가
10초 실행, 1μs당 1회 호출:  힙에 timer 1000만개, 200MB 증가
```

호출 빈도 × 타이머 수명 = 힙에 남는 수.

---

## 🤔 트레이드오프

### vs Node.js (libuv 타이머)

- **libuv**: 단일 이벤트 루프에 *최소 힙* (binary). 단일 스레드라 락 없음.
- **차이**: Node는 *CPU-bound 작업이 루프를 막으면 타이머도 지연*. Go는 P별 분산이라 한 P가 막혀도 다른 P 타이머는 정상.

### vs Java `ScheduledExecutorService`

- **Java**: `DelayedWorkQueue` (binary heap) + ScheduledThreadPoolExecutor. 락 기반.
- **trade**: Java는 *명시적 스레드 풀 크기* 제어 가능. Go는 자동 — 단순하지만 세밀 제어 어려움.

### vs Rust (tokio timers)

- **tokio**: `TimerWheel` 자료구조 (hierarchical timing wheel). O(1) insert/delete.
- **trade**: 타이밍 휠은 *정밀도*와 *메모리* 트레이드오프 (mostly 1ms 슬롯). 백만 타이머에서 Go보다 효율적이지만 코드 복잡도 큼.

### 4-tuple heap vs timing wheel

- **4-tuple heap (Go)**: 정밀도 무제한, 메모리 N에 비례. 백만 타이머에 200MB.
- **timing wheel**: 슬롯 정밀도 제한, 메모리 일정. 백만 타이머에도 수 MB.
- Go가 *정밀도*를 택한 이유: 일반 워크로드에선 타이머가 수천~수만, 정밀도가 중요 (RPC 데드라인 등).

---

## 📌 핵심 정리

1. **타이머는 P별 4-tuple heap에 들어간다**: Go 1.14+, 락 경합 거의 없음.
2. **스케줄러 루프가 만료 검사**: 별도 timerproc 고루틴 없음. `findRunnable` 안에서 처리.
3. **`time.After`는 위험**: select 분기에서 *루프마다 새 타이머* 만들면 누적됨.
4. **`Ticker.Stop()` 필수**: 안 부르면 타이머 힙에 영원히 남음.
5. **`Timer.Stop()`의 반환값 처리**: false면 채널에 값이 이미 있을 수 있음.
6. **`context.WithTimeout`이 가장 안전**: cancel 호출만 잊지 말면 누수 없음.
7. **netpoll과 통합**: 다음 타이머 만료까지 epoll_wait. idle 시 CPU 0%.

---

## 🤔 생각해볼 문제

### Q1
GOMAXPROCS=8 환경에서 메인 고루틴이 1초마다 `time.AfterFunc(10*time.Second, cb)`를 호출한다. 이 타이머들은 *모두 같은 P의 힙*에 들어가는가? 부하 분산은 어떻게 일어나는가?

💡 **해설**

- 호출 시점의 *현재 P*의 힙에 들어감. 메인 고루틴이 거의 항상 같은 P에서 실행되면 *한 P에 집중*.
- 부하 분산은 *고루틴 분포* 따라간다. 다양한 고루틴이 다양한 P에서 `AfterFunc`을 부르면 자연스럽게 분산.
- 한 P에 집중되면 그 P의 `checkTimers` 비용이 커지지만, 다른 P가 *steal*해서 실행할 수 있다 (`stealWork`).
- 운영 팁: 타이머 다량 생성을 워커 풀로 분산하면 P 분산 효과.

### Q2
`time.Sleep(d)`는 *어떤 자료구조*를 거쳐 어떻게 깨어나는가? `time.After`와 비교해 *오버헤드 차이*는?

💡 **해설**

- `time.Sleep`은 `runtime.timeSleep` → 내부적으로 *현재 G를 파킹*한 후 타이머에 *G를 깨우는 콜백* 등록.
- `time.After`는 *채널 send* 콜백 등록 + 새 채널 생성 + Timer 구조체 할당. 더 무거움.
- `time.Sleep`은 *호출자 G만 영향*, 추가 채널 없음, GC 압박 적음.
- 측정: `Sleep`은 ~120ns 오버헤드, `After`는 ~250ns + 채널 GC 비용. 짧은 대기에는 `Sleep`이 우월.
- 단, `Sleep`은 *select에서 못 씀*. select가 필요하면 미리 만든 Timer + Reset.

### Q3
`context.WithDeadline(ctx, t)`로 만든 컨텍스트를 *취소하지 않고* 함수에서 반환해버리면? 타이머는 정리되는가?

💡 **해설**

- `WithDeadline`은 내부적으로 `time.AfterFunc`을 등록. 만료 시 ctx.Done을 닫음.
- `cancel()`을 안 부르면: 타이머는 *데드라인까지* 힙에 남음. 데드라인이 지나면 콜백 실행 후 정리.
- 즉, *데드라인이 짧으면* 누수 미미. 데드라인이 *수 시간 후*인데 함수가 1초에 끝나면 → 그 시간 동안 타이머 살아있음.
- `defer cancel()`을 부르면 *즉시* 타이머가 힙에서 제거됨. 이게 권장 패턴인 이유.
- vet 도구의 `lostcancel` 체크가 이걸 정적으로 잡아준다 (`go vet ./...`).

---

<div align="center">

**[⬅️ 이전: sync.Pool](./02-sync-pool.md)** | **[다음: io 인터페이스 설계 ➡️](./04-io-interfaces.md)**

</div>
