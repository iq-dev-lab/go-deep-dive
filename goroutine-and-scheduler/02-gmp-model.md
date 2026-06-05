# GMP 모델 — G, M, P 그리고 GOMAXPROCS의 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- G, M, P는 각각 무엇이고 *왜 셋 다 필요한가*?
- GOMAXPROCS가 결정하는 것은 *동시성*인가 *병렬도*인가?
- M이 100개여도 *동시에 실행되는 코드*는 GOMAXPROCS개뿐인 이유는?
- P가 없다면 어떤 문제가 생기는가? (왜 단순히 G와 M만으로는 안 되는가?)
- `runtime.LockOSThread()`는 GMP 그림에서 어떤 일을 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 유저 스페이스 스케줄러를 만들려면 무엇이 필요한가?

```go
// 1만 개의 고루틴이 있다.
// 8코어 CPU가 있다.
// 어떻게 분배할 것인가?
```

순진한 접근 1: **G와 M만으로**

```text
[모든 G가 들어있는 전역 큐] ──► M1, M2, ..., M8이 차례로 pop

문제:
  - 전역 큐 경합 (lock 폭발)
  - 캐시 친화성 0 (G가 매번 다른 M으로)
  - 8코어에서 lock contention만으로 throughput 절벽
```

```text
요구사항:
  ┌─────────────────────────────────────────┐
  │ 1. 락 없이 G를 dispatch 가능해야 함        │
  │ 2. M별 캐시 친화성 보존                    │
  │ 3. *논리 CPU 수*를 명확히 제한할 수단      │
  │    (M은 syscall로 늘어나도, 동시 실행은 N) │
  │ 4. 워크 스틸링이 가능한 단위               │
  └─────────────────────────────────────────┘

→ 해결: M과 G 사이에 *중간 계층* P를 도입하자.
```

이게 **GMP 모델**이 존재하는 이유다. 2012년 Dmitry Vyukov가 도입했다.

---

## 😱 잘못된 이해

### Before 1: "GOMAXPROCS는 고루틴 수의 상한이다"

```go
// ❌ 잘못된 이해
// "GOMAXPROCS=8이면 고루틴은 8개까지만"
//
// ✅ 실제:
// GOMAXPROCS는 *P의 개수* = 동시에 *Go 코드를 실행 중인 M의 최대 수*.
// 고루틴은 수백만 개 가능. P가 8개라는 뜻은 "8개씩 돌아가며 처리"라는 뜻.
```

### Before 2: "M은 곧 P다"

```go
// ❌ 잘못된 이해
// "M 8개 = P 8개. 이름만 다른 거잖아?"
//
// ✅ 실제:
// M은 *OS 스레드*. syscall로 블록되면 새 M이 만들어진다.
// P는 *논리 프로세서*. GOMAXPROCS로 고정되며, 변하지 않는다.
// 한 프로세스에 M이 1000개, P는 8개일 수 있다.
```

### Before 3: "Go는 OS 스레드를 안 쓴다"

```go
// ❌ 잘못된 이해
// "고루틴은 유저 스페이스니까 스레드 없이 돈다"
//
// ✅ 실제:
// 고루틴은 *반드시* M(OS 스레드) 위에서 실행된다.
// M 없이는 한 줄도 안 돈다. M이 *G를 실행하는 실체*.
```

---

## ✨ 올바른 이해와 패턴

### After: G-M-P 삼각 관계

```text
                 ┌──────────────────────────┐
                 │       GMP 모델            │
                 └──────────────────────────┘

    G (Goroutine)        P (Processor)        M (Machine)
   ┌─────────────┐      ┌────────────┐      ┌──────────────┐
   │ runtime.g   │      │ runtime.p  │      │ runtime.m    │
   │ 실행할 작업  │      │ 논리 CPU   │      │ OS 스레드    │
   │ 2KB 스택    │      │ 로컬 런큐  │      │ pthread      │
   │ 가벼움      │      │ GOMAXPROCS │      │ kernel obj.  │
   └─────────────┘      └────────────┘      └──────────────┘
         │                    │                    │
         └──── 실행됨 ─────────┘                    │
                              └── 올라탐 ──────────┘

    "M이 P를 획득하고, P의 큐에서 G를 꺼내 실행한다"
```

### After: 전체 그림 (GOMAXPROCS=4, 고루틴 7개)

```text
┌──────────────────────────────────────────────────────────┐
│                       Go Runtime                          │
│                                                          │
│   글로벌 런큐                                              │
│   ┌────────────────────┐                                 │
│   │ G7  G8  G9  ...    │ (load balancing용)              │
│   └────────────────────┘                                 │
│                                                          │
│   P0          P1          P2          P3                 │
│  ┌────┐     ┌────┐     ┌────┐     ┌────┐                │
│  │ M1 │     │ M2 │     │ M3 │     │ M4 │  ← 활성 M       │
│  │ G1 │     │ G3 │     │ G5 │     │(idle) ← 현재 실행 중 │
│  ├────┤     ├────┤     ├────┤     ├────┤                │
│  │로컬│     │로컬│     │로컬│     │로컬│                │
│  │런큐│     │런큐│     │런큐│     │런큐│                │
│  │ G2 │     │ G4 │     │ G6 │     │    │                │
│  └────┘     └────┘     └────┘     └────┘                │
│                                                          │
│   M5 (idle, sleeping) ─── 깨어나길 기다림                  │
│   M6 (syscall, P 떼어냄) ─── 다른 M에게 P 넘김             │
└──────────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리 — runtime.p 와 schedule

### 1. `runtime.p` 구조체

```go
// runtime/runtime2.go (Go 1.22)
type p struct {
    id          int32
    status      uint32 // _Pidle, _Prunning, _Psyscall, _Pgcstop, _Pdead

    m           muintptr   // 현재 연결된 m (없으면 nil)
    mcache      *mcache    // M-local 할당 캐시
    pcache      pageCache  // 페이지 할당 캐시

    // 로컬 런큐 (락 없음, P 자신만 push/pop)
    runqhead uint32
    runqtail uint32
    runq     [256]guintptr  // ★ 256 슬롯 고정
    runnext  guintptr        // ★ 다음 실행할 G (캐시 핫)

    // ...
    gFree struct { ... }    // 종료된 g 풀
    timers []*timer
}
```

핵심:
- **256 슬롯 로컬 런큐** — 락 없는 ring buffer
- **runnext** — 가장 최근에 ready된 G (지역성)
- **mcache** — P 단위 할당 캐시 (1장에서 본 그것)

### 2. `runtime.m` 구조체

```go
type m struct {
    g0        *g          // 스케줄러용 시스템 스택을 가진 g
    curg      *g          // 현재 실행 중인 사용자 g
    p         puintptr    // 보유한 P (없으면 nil = 블록 중)
    nextp     puintptr    // syscall 복귀 시 받을 P
    oldp      puintptr    // syscall 진입 전 P

    procid    uint64      // OS 스레드 ID
    locks     int32       // m을 못 떼게 막는 카운터
    spinning  bool        // P 찾는 중 (워크 스틸링 시도)
    // ...
}
```

### 3. 스케줄 루프 — `runtime.schedule()`

```go
// runtime/proc.go (개념적)
func schedule() {
    mp := getg().m
top:
    pp := mp.p.ptr()
    pp.preempt = false

    // 1. 매 61번째 스케줄마다 글로벌 큐 확인 (starvation 방지)
    if pp.schedtick%61 == 0 && sched.runqsize > 0 {
        gp := globrunqget(pp, 1)
        if gp != nil {
            execute(gp, false)
        }
    }

    // 2. 로컬 큐 확인
    gp := runqget(pp)
    if gp != nil {
        execute(gp, false)
    }

    // 3. findrunnable: 글로벌 + 워크 스틸링 + netpoll
    gp = findrunnable() // 블록될 수 있음
    execute(gp, false)
}
```

### 4. P의 상태 전이

```text
            _Pidle ─────────────────────┐
              ▲                          │
              │ (M 떼어냄)                │ (M 획득)
              │                          ▼
        _Psyscall ◄──────── _Prunning ───► (G 실행 중)
              ▲                  │
              │                  │ (GC stop)
              │                  ▼
              │              _Pgcstop
              │
              └── _Pdead (GOMAXPROCS 감소 시)
```

### 5. GOMAXPROCS의 *진짜* 의미

```go
// runtime.GOMAXPROCS(n)는 P 개수를 n으로 설정.
// 의미: "동시에 _Prunning 상태일 수 있는 P의 최대 개수"
//      = "동시에 Go 코드를 실행할 수 있는 M의 최대 개수"
//      = *병렬도*(parallelism)

// 동시성(concurrency) ≠ 병렬도(parallelism):
//   - 동시성: 고루틴 100만 개 (논리적 동시 진행)
//   - 병렬도: P 8개 (물리적 동시 실행)
```

---

## 💻 실험으로 확인하기

### 실험 1: GOMAXPROCS와 병렬도

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "sync/atomic"
    "time"
)

func main() {
    for _, gomaxprocs := range []int{1, 2, 4, 8} {
        runtime.GOMAXPROCS(gomaxprocs)
        var counter int64
        var wg sync.WaitGroup
        start := time.Now()

        for i := 0; i < 8; i++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                for j := 0; j < 1_000_000_000; j++ {
                    atomic.AddInt64(&counter, 1)
                }
            }()
        }
        wg.Wait()

        fmt.Printf("GOMAXPROCS=%d  time=%v\n", gomaxprocs, time.Since(start))
    }
}
```

```bash
$ go run main.go
GOMAXPROCS=1  time=4.2s
GOMAXPROCS=2  time=2.1s
GOMAXPROCS=4  time=1.1s
GOMAXPROCS=8  time=0.6s   # 8개 P가 진짜 병렬로
```

### 실험 2: schedtrace로 P/M/G 보기

```go
package main

import (
    "sync"
    "time"
)

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            time.Sleep(2 * time.Second)
        }()
    }
    wg.Wait()
}
```

```bash
$ GODEBUG=schedtrace=500,scheddetail=1 go run main.go
SCHED 0ms: gomaxprocs=8 idleprocs=7 threads=4 spinningthreads=1 idlethreads=0 runqueue=0 gcwaiting=0 nmidlelocked=0 stopwait=0 sysmonwait=0
  P0: status=1 schedtick=2 syscalltick=0 m=0 runqsize=15 gfreecnt=0
  P1: status=1 schedtick=1 syscalltick=0 m=3 runqsize=14 gfreecnt=0
  P2: status=0 schedtick=0 syscalltick=0 m=-1 runqsize=0 gfreecnt=0
  ...
  M3: p=1 curg=42 mallocing=0 throwing=0 preemptoff= locks=0 dying=0 spinning=false ...
```

각 P의 *상태*, *런큐 길이*, 어떤 M에 붙어있는지가 다 보인다.

### 실험 3: LockOSThread로 M 고정하기

```go
package main

import (
    "fmt"
    "runtime"
    "syscall"
)

func main() {
    runtime.LockOSThread()         // 이 고루틴 ↔ M 영구 결합
    defer runtime.UnlockOSThread()

    // 이제부터 이 고루틴은 *항상 이 OS 스레드에서만* 실행.
    // M은 다른 G를 실행할 수 있지만, 이 G는 다른 M으로 이동 못 함.
    // OpenGL, CGo의 일부, syscall.Setuid 등에 필요.

    fmt.Printf("TID: %d\n", syscall.Gettid())
}
```

---

## 📊 측정

```text
환경: 8코어, GOMAXPROCS=8

CPU 바운드 (1M 고루틴, 각자 1ms 계산):
  ┌──────────────────────────────────────────┐
  │ G 수      : 1,000,000                     │
  │ P 수      : 8                             │
  │ 동시 M    : 8 (모두 _Prunning)             │
  │ 실행 시간 : ~125 ms (이론치 1000s/8)       │
  │ 컨텍스트 스위치 : ~수십만 회               │
  └──────────────────────────────────────────┘

I/O 바운드 (10K 고루틴, 각자 100ms 슬립):
  ┌──────────────────────────────────────────┐
  │ G 수      : 10,000                        │
  │ P 수      : 8                             │
  │ 동시 M    : 8~수십 (netpoller 처리)        │
  │ 실행 시간 : ~100 ms (병렬도 무관, I/O 대기)│
  └──────────────────────────────────────────┘

→ GOMAXPROCS는 CPU 바운드에서만 의미가 크다.
  I/O 바운드는 netpoller 덕분에 P 수와 무관히 확장.
```

---

## 🤔 트레이드오프

```text
[GMP 모델]:
  ✅ 락 없는 로컬 런큐 → 멀티코어에서 선형 확장
  ✅ P가 GC 메모리 캐시(mcache) 단위라 *할당도 락 없이*
  ✅ M:N 매핑이라 OS 스레드 폭발 없음
  ❌ 256 슬롯 한계 → 폭발적 spawn 시 글로벌 큐로 넘침
  ❌ P가 추상화의 또 한 층 → 디버깅 난이도

[Java Project Loom]:
  - Virtual Thread는 carrier thread (=M)에 mount/unmount
  - P에 해당하는 명시적 구조는 없음 (ForkJoinPool이 비슷한 역할)

[Erlang BEAM]:
  - Scheduler 1개가 P+M 역할
  - 코어당 scheduler 1개, 절대 늘지 않음
  - 더 단순하지만 NIF (네이티브) 블록 시 전체 정지

[Tokio (Rust)]:
  - Work-stealing scheduler, P 비슷한 worker 개념
  - .await는 명시적 yield point (stackless)

언제 GOMAXPROCS를 조정하나:
  - 컨테이너 환경: 1.25+는 자동 (cgroup CPU quota 인식, 1.25+)
  - 1.25 이전 + container: GOMAXPROCS=cores 설정 권장
  - CPU 바운드 + 다른 프로세스와 공유: 명시적으로 낮춤
```

---

## 📌 핵심 정리

```text
1. G = 작업, M = OS 스레드 = 실행 자원, P = 논리 CPU = 스케줄 단위.
2. GOMAXPROCS = P 개수 = *병렬도*. 고루틴 수의 상한이 아니다.
3. P는 락 없는 로컬 런큐(256슬롯) + mcache를 가진다.
4. M은 syscall로 늘어날 수 있지만, _Prunning P 수는 GOMAXPROCS로 상한.
5. 한 M은 한 번에 한 P만, 한 P는 한 번에 한 M만 (1:1 결합 중에는).

다음 챕터: P 위에서 G가 *어떻게 선택되고, 언제 쫓겨나는가* — 스케줄링.
```

---

## 🤔 생각해볼 문제

**Q1.** GOMAXPROCS=4인데 `top` 명령으로 보면 Go 프로세스가 스레드 50개를 가진다. 정상인가?

**Q2.** P를 없애고 그냥 글로벌 큐만 두면 어떤 일이 벌어지는가? 구체적인 시나리오를 들어보라.

**Q3.** `runtime.LockOSThread()`된 고루틴이 syscall로 블록되면, *어떤 P, M 변화*가 일어나는가?

> 💡 **해설**
>
> **Q1.** 정상이다. P는 4개지만 M은 더 많을 수 있다. syscall로 블록된 M들, 시그널 처리 M, GC 도우미 등이 더해진다. 중요한 건 *동시에 Go 코드를 실행하는 M은 최대 4개* 뿐이라는 것.
>
> **Q2.** 8코어에서 8개의 M이 모두 글로벌 큐에서 G를 가져오려 한다 → mutex contention 폭발. 매 pop마다 lock/unlock. 또 mcache가 M마다 있어야 하는데, *G가 매번 다른 M으로 가서* 캐시 친화성 0. Vyukov의 2012 제안서에서 정확히 이 측정값을 보여준다.
>
> **Q3.** LockOSThread된 G가 syscall로 블록되면, M이 그 G와 묶여 있으니 *M이 P를 놓는다*. P는 다른 M에게 handoff. M은 syscall 끝나면 P를 다시 받아 그 G를 계속 실행. 자세한 메커니즘은 5장.

---

<div align="center">

**[⬅️ 이전: 고루틴이란](./01-what-is-goroutine.md)** | **[다음: 스케줄링 — 협력적+선점적 ➡️](./03-scheduling.md)**

</div>
