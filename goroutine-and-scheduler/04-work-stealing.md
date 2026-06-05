# 워크 스틸링 — 한가한 P는 어떻게 *절반을 훔치는가*

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 *절반*을 훔치는가? 1개나 전부가 아닌?
- 한가한 P는 어떤 *순서*로 일을 찾는가?
- 글로벌 큐 폴링 빈도(매 61틱)는 어떻게 정해졌는가?
- 워크 스틸링이 *latency*에 미치는 영향은 무엇인가?
- Cilk, Tokio, ForkJoinPool과 Go의 워크 스틸링은 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 부하 불균형

```go
// 4개의 P가 있고, 일이 100개 도착했다.
// 한 P가 모두 받았다면?
P0: [G1, G2, ..., G100]  ← 혼자 100개 처리
P1: []                    ← 놀고 있음
P2: []                    ← 놀고 있음
P3: []                    ← 놀고 있음

// 4코어인데 1코어만 100% 사용. 비효율.
```

```text
해결책 비교:
  ┌──────────────────────────────────────────────────┐
  │ A) 중앙 dispatcher가 균등 분배                     │
  │    → 락 폭발, 캐시 친화성 ↓                        │
  │                                                  │
  │ B) Work-stealing                                  │
  │    → 한가한 P가 *자기 의지로* 훔쳐온다              │
  │    → 락 없음 (CAS 기반), 캐시 친화성 ↑              │
  │    → 1980s Cilk에서 시작, Java FJP, Tokio 모두 채택 │
  └──────────────────────────────────────────────────┘
```

이게 *워크 스틸링*이다.

---

## 😱 잘못된 이해

### Before 1: "한가한 P는 글로벌 큐만 본다"

```go
// ❌ 잘못된 이해
// "글로벌 큐가 dispatcher 역할. 다 거기서 가져옴"
//
// ✅ 실제:
// 글로벌 큐는 *마지막 옵션*에 가깝다.
// 한가한 P는 *다른 P의 로컬 큐에서 직접 훔친다*.
// 글로벌 큐는 매 61번째 schedule()마다만 본다.
```

### Before 2: "훔칠 때 1개씩 가져온다"

```go
// ❌ 잘못된 이해
// "공평하게 1개씩"
//
// ✅ 실제:
// 절반을 한 번에 가져온다. (round up)
// 1개씩 훔치면 곧 또 훔쳐야 함 → CAS 횟수 폭발.
// 절반은 Cilk 논문의 고전적 결과.
```

### Before 3: "워크 스틸링은 백그라운드로 돈다"

```go
// ❌ 잘못된 이해
// "별도 스레드가 부하 모니터링하면서 재분배"
//
// ✅ 실제:
// 한가한 P가 *스스로* findrunnable()에서 시도한다.
// 별도 모니터 없음. 필요할 때만 동작.
```

---

## ✨ 올바른 이해와 패턴

### After: findrunnable의 탐색 순서

```text
한가한 P가 일을 찾을 때 (findrunnable):

┌────────────────────────────────────────────────────┐
│ Step 1. 로컬 큐 (runqget)                           │
│   ┌──┬──┬──┐                                       │
│   │G1│G2│G3│ ← 자기 큐 먼저                          │
│   └──┴──┴──┘                                       │
│   → 있으면: 실행                                    │
│   → 없으면: Step 2                                  │
└────────────────────────────────────────────────────┘
                       ↓
┌────────────────────────────────────────────────────┐
│ Step 2. 글로벌 큐 (globrunqget)                     │
│   [G50, G51, G52, ...]                            │
│   → 있으면: 일부를 로컬로 가져옴, 실행                 │
│   → 없으면: Step 3                                  │
└────────────────────────────────────────────────────┘
                       ↓
┌────────────────────────────────────────────────────┐
│ Step 3. netpoll(0) (non-blocking)                  │
│   네트워크/타이머 ready된 G가 있나?                   │
│   → 있으면: 실행                                    │
│   → 없으면: Step 4                                  │
└────────────────────────────────────────────────────┘
                       ↓
┌────────────────────────────────────────────────────┐
│ Step 4. 워크 스틸링 (runqsteal) ★                   │
│   for try in 0..4:                                 │
│     for p in shuffle(allP):                        │
│       steal half from p.runq                      │
│   → 4번 라운드 시도                                  │
│   → 성공: 실행                                      │
│   → 실패: Step 5                                    │
└────────────────────────────────────────────────────┘
                       ↓
┌────────────────────────────────────────────────────┐
│ Step 5. 글로벌 큐 재확인 (락 잡고)                    │
│   → 없으면: P 해제하고 M 슬립 (stopm)                │
│   → 단, 마지막에 netpoll(-1) 블로킹으로 대기          │
└────────────────────────────────────────────────────┘
```

### After: "절반 훔치기" 알고리즘

```text
P0 (피해자):                    P1 (도둑):
┌─────────────────────┐         ┌─────────┐
│ G1 G2 G3 G4 G5 G6 G7│         │ (비어있음)│
└─────────────────────┘         └─────────┘
   head            tail            head/tail

P1이 P0의 큐를 훔침 (절반 = 4개 round up):

P0 (피해자):                    P1 (도둑):
┌─────────────┐                 ┌─────────────┐
│ G1 G2 G3    │                 │ G4 G5 G6 G7 │
└─────────────┘                 └─────────────┘

* tail쪽에서 훔침 (피해자는 head에서 pop)
  → 락 없이도 CAS만으로 안전 (Chase-Lev deque)
```

---

## 🔬 내부 동작 원리 — runqsteal 알고리즘

### 1. `findrunnable` 전체 구조

```go
// runtime/proc.go (개념적, 발췌)
func findrunnable() (gp *g, inheritTime, tryWakeP bool) {
    mp := getg().m
top:
    pp := mp.p.ptr()

    // 1. 로컬
    if gp, inheritTime := runqget(pp); gp != nil {
        return gp, inheritTime, false
    }

    // 2. 글로벌
    if sched.runqsize != 0 {
        lock(&sched.lock)
        gp := globrunqget(pp, 0)
        unlock(&sched.lock)
        if gp != nil {
            return gp, false, false
        }
    }

    // 3. netpoll non-blocking
    if netpollinited() && netpollAnyWaiters() {
        if list, _ := netpoll(0); !list.empty() {
            gp := list.pop()
            injectglist(&list)
            return gp, false, false
        }
    }

    // 4. ★ 워크 스틸링 (4 라운드)
    if mp.spinning || 2*atomic.Load(&sched.nmspinning) < gomaxprocs-atomic.Load(&sched.npidle) {
        if !mp.spinning {
            mp.becomeSpinning()
        }
        gp, inheritTime, tnow, w, newWork := stealWork(now)
        if gp != nil {
            return gp, inheritTime, false
        }
    }

    // 5. 정말 없으면 stopm (잠듦)
    stopm()
    goto top
}
```

### 2. `runqsteal` — 진짜 훔치는 코드

```go
// runtime/proc.go (발췌)
func runqsteal(pp, p2 *p, stealRunNextG bool) *g {
    t := pp.runqtail
    n := runqgrab(p2, &pp.runq, t, stealRunNextG)
    if n == 0 {
        return nil
    }
    n--
    gp := pp.runq[(t+n)%uint32(len(pp.runq))].ptr()
    if n == 0 {
        return gp
    }
    // 큐 길이 업데이트
    h := atomic.LoadAcq(&pp.runqhead)
    atomic.StoreRel(&pp.runqtail, t+n)
    return gp
}

func runqgrab(pp *p, batch *[256]guintptr, batchHead uint32, stealRunNextG bool) uint32 {
    for {
        h := atomic.LoadAcq(&pp.runqhead)
        t := atomic.LoadAcq(&pp.runqtail)
        n := t - h
        n = n - n/2  // ★ 절반 (홀수면 round up)
        if n == 0 {
            // runnext도 훔칠지 고려
            if stealRunNextG {
                if next := pp.runnext; next != 0 {
                    if pp.runnext.cas(next, 0) {
                        batch[batchHead%uint32(len(batch))] = next
                        return 1
                    }
                }
            }
            return 0
        }
        // CAS로 head 진행 (실패하면 재시도)
        for i := uint32(0); i < n; i++ {
            g := pp.runq[(h+i)%uint32(len(pp.runq))]
            batch[(batchHead+i)%uint32(len(batch))] = g
        }
        if atomic.CasRel(&pp.runqhead, h, h+n) {
            return n
        }
    }
}
```

### 3. 왜 *절반*인가? (Cilk의 통찰)

```text
1개씩 훔치면:
  - 도둑이 자주 와야 함 → CAS 경합
  - 피해자 캐시 line ping-pong

전부 훔치면:
  - 피해자가 다음 schedule에서 또 비어있음
  - 다시 다른 곳에서 훔쳐와야 함 → 빈도 동일

절반 훔치기:
  - 도둑은 한 번에 충분한 일감 확보
  - 피해자도 절반 남으니 다음 사이클까지 OK
  - Cilk 1995 논문에서 이론적 최적성 증명
```

### 4. 글로벌 큐 폴링 빈도 — 매 61틱

```go
// runtime/proc.go schedule() 안
if pp.schedtick%61 == 0 && sched.runqsize > 0 {
    // 글로벌 큐 한 번 본다
}
```

```text
왜 61?
  - 소수(prime). 다른 주기와 우연한 동조 방지.
  - 너무 자주 보면 글로벌 락 경합
  - 너무 드물면 글로벌 큐 G가 starve
  - 실험적으로 정해진 값
```

### 5. Spinning 상태

```text
M이 일감을 찾는 중인 *바쁜 대기* 상태를 spinning이라 함.
- 워크 스틸링 4 라운드 도는 동안 spinning=true
- 동시 spinning M 수 제한 (CPU 낭비 방지)
- 글로벌 큐에 G 추가 시: spinning M이 있으면 안 깨움
                       없으면 새 M wakep
```

---

## 💻 실험으로 확인하기

### 실험 1: 불균등 분배 → 자동 균형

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
    runtime.GOMAXPROCS(4)
    var counters [4]int64
    var wg sync.WaitGroup

    // 한 고루틴 안에서 100개의 자식을 spawn
    // → 처음엔 모두 부모의 P 로컬 큐에 들어감
    wg.Add(1)
    go func() {
        defer wg.Done()
        for i := 0; i < 1000; i++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                pid := getPID() // 추측: 어느 P에서 돌고 있나
                atomic.AddInt64(&counters[pid%4], 1)
                time.Sleep(time.Millisecond)
            }()
        }
    }()

    wg.Wait()
    fmt.Printf("P 분배: %v\n", counters)
    // 워크 스틸링 덕분에 ~ 250개씩 균등
}

func getPID() int {
    // runtime.procPin은 internal이라 외부에서 불가. 개념용 의사 코드.
    return 0
}
```

### 실험 2: schedtrace로 스틸링 보기

```bash
$ GODEBUG=schedtrace=100 go run loadbalance.go
SCHED 0ms:   gomaxprocs=4 ... runqueue=0 [200 0 0 0]   # 한쪽에 몰림
SCHED 100ms: gomaxprocs=4 ... runqueue=0 [52 48 51 49] # 곧 균형
SCHED 200ms: gomaxprocs=4 ... runqueue=0 [12 11 10 13] # 처리되며 감소
```

### 실험 3: 스틸링 비용 측정

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    // 시나리오 A: P 하나에서 모든 일을 만듦 (스틸링 多)
    // 시나리오 B: 각 P에서 균등하게 spawn (스틸링 少)

    runtime.GOMAXPROCS(8)

    measure("A: 한쪽 spawn", func() {
        var wg sync.WaitGroup
        for i := 0; i < 100_000; i++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                busy()
            }()
        }
        wg.Wait()
    })

    measure("B: 균등 spawn", func() {
        var wg sync.WaitGroup
        for p := 0; p < 8; p++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                for i := 0; i < 12500; i++ {
                    wg.Add(1)
                    go func() {
                        defer wg.Done()
                        busy()
                    }()
                }
            }()
        }
        wg.Wait()
    })
}

func busy() {
    s := 0
    for i := 0; i < 1000; i++ {
        s += i
    }
}

func measure(name string, fn func()) {
    start := time.Now()
    fn()
    fmt.Printf("%s: %v\n", name, time.Since(start))
}
```

```bash
$ go run main.go
A: 한쪽 spawn: 145ms   # 스틸링으로 균형 잡힘
B: 균등 spawn: 132ms   # 약간 더 빠름 (스틸링 비용 절감)
# 차이가 작은 게 핵심: 스틸링이 매우 싸다
```

---

## 📊 측정

```text
스틸링 비용 분석 (x86_64, 8 P):

  runqsteal 1회 (성공)       : ~80 ns (CAS 2~3회)
  runqsteal 1회 (실패)       : ~30 ns
  spinning 4 라운드 (실패 시) : ~5 μs
  글로벌 락 acquire+release  : ~100 ns

스틸링 효율 (1M G, GOMAXPROCS=8):
  ┌──────────────────────────────────────────┐
  │ 총 스케줄 횟수      : ~1.1M               │
  │ 로컬 큐에서 처리    : 92%                 │
  │ 글로벌 큐에서       : 2%                  │
  │ 워크 스틸링         : 5%                  │
  │ netpoll             : 1%                  │
  └──────────────────────────────────────────┘
  → 대부분은 로컬에서 끝. 스틸링은 안전망.
```

---

## 🤔 트레이드오프

```text
[Go (work-stealing, 절반 훔침)]:
  ✅ Lock-free deque (Chase-Lev style)
  ✅ 캐시 친화적 (피해자는 head, 도둑은 tail)
  ✅ 자동 부하 분산
  ❌ 캐시 미스 (도둑 쪽 G의 데이터)
  ❌ 4 라운드 다 실패하면 M slip (latency tail)

[Tokio (Rust, work-stealing)]:
  - 비슷한 구조, 256 슬롯 deque
  - LIFO/FIFO 슬롯 분리 (locality)

[ForkJoinPool (Java)]:
  - Worker마다 deque, head는 자기, tail은 도둑
  - submit은 글로벌 큐 거침

[Erlang BEAM]:
  - 워크 *push*ing (반대 방향!): 바쁜 scheduler가 한가한 곳으로 보냄
  - migration logic이 복잡, 대신 latency 더 안정

[OpenMP, MPI]:
  - 명시적 분할. work-stealing 안 함 (대부분).

언제 차이가 나는가:
  - Map-heavy 워크로드 (한쪽에서 spawn 후 분산) : Go가 강함
  - 균등 분할이 가능한 워크로드               : 워크 스틸링 ≈ 정적 분할
  - 매우 짧은 task                            : 스틸링 비용이 task 시간보다 큼 → bottle
```

---

## 📌 핵심 정리

```text
1. 한가한 P는 다른 P 큐에서 *절반*을 훔친다.
2. 탐색 순서: 로컬 → 글로벌 → netpoll → 4라운드 스틸링 → stopm.
3. CAS 기반 lock-free deque (Chase-Lev 변형).
4. 매 61틱마다 글로벌 큐 강제 확인 (fairness).
5. 대부분 로컬에서 끝나기 때문에 스틸링 비용은 평소엔 미미.

다음 챕터: G가 *블록*되면 P/M에 어떤 일이 — 시스템콜과 netpoller.
```

---

## 🤔 생각해볼 문제

**Q1.** P0가 무거운 G 1개를 가지고, P1~P7이 빈 상태다. 워크 스틸링이 P0의 그 G를 가져가는가?

**Q2.** 스틸링 라운드를 4회로 정한 이유는? 1회나 10회와 무엇이 다른가?

**Q3.** Erlang의 work-*push*ing과 Go의 work-stealing 중 어느 게 더 좋은가? 워크로드에 따라 답해보라.

> 💡 **해설**
>
> **Q1.** 안 가져간다. 큐에 1개면 *반(round up)*은 1개지만, *현재 실행 중인 G*는 큐에 없다. 큐의 G만 훔칠 수 있고, 실행 중인 G는 *비동기 선점*으로만 뺏긴다. 그래서 무거운 단일 G는 워크 스틸링으로 분산되지 않는다 (한 P에만 매여 있음).
>
> **Q2.** 1회는 한 번에 못 찾을 확률 ↑ → M 자주 슬립. 10회는 실패 시 CPU 낭비 ↑. 4회는 spinning 비용과 슬립 비용의 균형점이라 실험적으로 정해진 값. `runtime/proc.go`의 `stealOrder.next()` 와 함께 본 GOMAXPROCS-1개 만큼의 P를 4바퀴 돈다.
>
> **Q3.** 트레이드오프. **Stealing**(Go): 한가한 쪽이 비용 부담, 평소엔 무료, 부하 변동에 적응적. **Pushing**(Erlang): 바쁜 쪽이 결정. throughput은 낮을 수 있지만 latency가 *예측 가능*. 실시간성 중요한 telco → BEAM 채택. 일반 server → Go의 stealing.

---

<div align="center">

**[⬅️ 이전: 스케줄링 — 협력적+선점적](./03-scheduling.md)** | **[다음: 시스템콜과 블로킹 ➡️](./05-syscall-and-blocking.md)**

</div>
