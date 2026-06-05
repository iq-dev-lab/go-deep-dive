# 스케줄링 — 협력적+선점적 — 함수 prologue부터 비동기 SIGURG까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 고루틴은 *언제* 다른 고루틴에게 CPU를 양보하는가?
- "협력적 스케줄링"이라는데, 왜 무한 루프에서도 GC가 동작하는가?
- Go 1.14에서 도입된 *비동기 선점*은 무엇이 비동기인가?
- 로컬 런큐 256 슬롯이 가득 차면 어떻게 되는가?
- `runtime.Gosched()`는 정확히 무엇을 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 누군가는 G를 *멈춰야 한다*

```go
// 만약 스케줄러가 한 번 G를 시작하면 끝까지 못 멈춘다면?
go func() {
    for {} // 무한 루프
}()
// → 이 G가 P를 영원히 점유. 다른 G들은 starve.
// → GC는 모든 G에게 "잠깐 멈춰"라고 해야 하는데 못 함.
// → 프로그램이 점점 죽어감.
```

```text
스케줄링의 두 축:

  협력적 (Cooperative)              선점적 (Preemptive)
  ─────────────────────             ───────────────────
  G가 *스스로* 양보               런타임이 *강제로* 빼앗음
  예: chan 송수신, syscall        예: 타이머 인터럽트
  비용 ↓ (체크포인트 일찍 정함)    비용 ↑ (시그널, 컨텍스트 저장)
  무한 루프에 약함                 강제로 멈출 수 있음

Go의 선택:
  - 함수 prologue에 *체크포인트* 삽입 (의사 협력적)
  - 1.14+: 진짜 비동기 선점 (SIGURG) 추가
  → 두 메커니즘을 *모두* 사용
```

---

## 😱 잘못된 이해

### Before 1: "Go는 완전히 협력적이다"

```go
// ❌ 잘못된 이해
// "고루틴은 yield해야만 다른 G가 돈다"
//
// ✅ 실제 (1.14+):
// 10ms 이상 G가 실행되면 sysmon이 SIGURG을 보낸다.
// 시그널 핸들러가 PC를 조작해 비동기 선점 진입.
// 이제는 무한 루프도 멈춘다.
```

### Before 2: "스케줄러는 ms마다 깨어나서 G를 돌린다"

```go
// ❌ 잘못된 이해
// "OS 스케줄러처럼 타임슬라이스 기반"
//
// ✅ 실제:
// Go 스케줄러는 *주기적으로 안 돈다*. 이벤트 기반:
//   - 함수 호출 시 stack growth check가 같이 선점 체크
//   - syscall 진입/복귀
//   - chan 송수신
//   - sysmon이 10ms+ G를 발견 시
```

### Before 3: "runtime.Gosched()는 sleep이다"

```go
// ❌ 잘못된 이해
// "Gosched는 잠깐 잔다"
//
// ✅ 실제:
// Gosched는 *현재 G를 글로벌 큐 뒤로* 보내고 schedule()을 부른다.
// sleep이 아니라 *즉시 다음 G로 전환*. 자기는 큐 뒤로 줄섬.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 가지 선점 메커니즘

```text
┌────────────────────────────────────────────────────────────┐
│                  Go 스케줄링 = 협력적 + 선점적                │
└────────────────────────────────────────────────────────────┘

[1] 협력적 yield 지점 (G가 스스로 멈춤)
  ┌──────────────────────────────────────────────────┐
  │ • chan 송수신 (블록 시)                            │
  │ • select 블록                                     │
  │ • time.Sleep                                      │
  │ • mutex.Lock 경합                                 │
  │ • syscall (entersyscall)                          │
  │ • runtime.Gosched()                               │
  │ • 함수 prologue의 stack growth check (선점 플래그) │
  └──────────────────────────────────────────────────┘

[2] 비동기 선점 (1.14+, sysmon이 강제)
  ┌──────────────────────────────────────────────────┐
  │ sysmon 발견: G가 10ms+ 실행 중                    │
  │       │                                          │
  │       ▼                                          │
  │ preemptone(P) → M.signalM(SIGURG)                │
  │       │                                          │
  │       ▼                                          │
  │ 시그널 핸들러가 PC를 asyncPreempt 함수로 점프     │
  │       │                                          │
  │       ▼                                          │
  │ asyncPreempt → mcall(gopreempt_m)                │
  │       │                                          │
  │       ▼                                          │
  │ schedule() 호출, 다른 G 선택                       │
  └──────────────────────────────────────────────────┘
```

### After: 런큐 구조

```text
[P0의 큐 구조]
  ┌─────────────────────────────────────────────┐
  │ runnext  : G42      ← 최우선 (지역성)         │
  ├─────────────────────────────────────────────┤
  │ 로컬 큐 (256 슬롯, lock-free ring buffer):   │
  │ ┌───┬───┬───┬───┬─────────────────┬───┐    │
  │ │G1 │G7 │G9 │G3 │  ...           │G5 │    │
  │ └───┴───┴───┴───┴─────────────────┴───┘    │
  │  head                              tail     │
  └─────────────────────────────────────────────┘

[글로벌 큐]
  ┌─────────────────────────────────────────────┐
  │ 무제한 linked list, mutex 필요               │
  │ - 로컬 큐 overflow 시 절반이 여기로           │
  │ - 매 61틱마다 P가 1개 가져옴 (starvation 방지)│
  │ - 네트워크 polling 결과도 여기                │
  └─────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리 — 협력적 + 선점적

### 1. 함수 prologue의 stack check가 곧 선점 체크

```text
컴파일러는 모든 (대부분의) 함수 앞에 이 코드를 삽입한다:

    CMPQ SP, 16(g)        ; SP > g.stackguard0?
    JLS  morestack         ; 작으면 stack grow OR 선점

핵심: g.stackguard0를 *0xFFFF...FFFF (StackPreempt)*로 만들면
      → 항상 morestack으로 점프
      → morestack 안에서 preempt 체크 → 진짜 스택 grow가 아니라
        schedule()로 빠짐!

이 트릭으로 "함수 호출 시점마다" 선점 가능.
```

### 2. 스케줄 루프 자세히

```go
// runtime/proc.go (개념적, 발췌)
func schedule() {
    mp := getg().m

    // 비상: STW 중이면 멈춤
    if sched.gcwaiting.Load() {
        gcstopm()
        goto top
    }

    // 1) 매 61틱마다 글로벌 큐 폴링 (fairness)
    pp := mp.p.ptr()
    if pp.schedtick%61 == 0 && sched.runqsize > 0 {
        if gp := globrunqget(pp, 1); gp != nil {
            execute(gp, false)
        }
    }

    // 2) 로컬 큐
    if gp, _ := runqget(pp); gp != nil {
        execute(gp, false)
    }

    // 3) findrunnable: 글로벌 → 워크 스틸링 → netpoll → idle
    gp, inheritTime, _ := findrunnable()
    execute(gp, inheritTime)
}
```

### 3. 비동기 선점 (Go 1.14, austin@)

```go
// runtime/preempt.go
// 비동기 선점은 1.14에 도입.
// 동기는 "if g.preempt {goto schedule}" 같이 명시적 체크.
// 비동기는 시그널로 강제.

func preemptM(mp *m) {
    signalM(mp, sigPreempt) // SIGURG
}

// 시그널 핸들러 (sighandler):
//   1) PC를 asyncPreempt 함수로 점프시키도록 수정
//   2) RET 명령이 나오면 원래 위치로 돌아옴 (= 일시 인터럽트)
//   3) asyncPreempt → mcall(gopreempt_m) → schedule()
```

```text
SIGURG을 고른 이유:
  - SIGUSR1/2는 사용자가 쓸 수 있음
  - SIGURG은 OOB 데이터용인데 Go가 안 씀
  - signal-safe 함수에서 안전
```

### 4. 로컬 큐 overflow → 글로벌로

```go
// runtime/proc.go - runqput 발췌
func runqput(pp *p, gp *g, next bool) {
    if next {
        // runnext에 넣기, 기존 runnext는 정규 큐로
        oldnext := pp.runnext
        pp.runnext = gp
        gp = oldnext // 기존 게 정규 큐로 들어감
    }

retry:
    h := atomic.LoadAcq(&pp.runqhead)
    t := pp.runqtail
    if t-h < uint32(len(pp.runq)) {
        pp.runq[t%uint32(len(pp.runq))] = gp
        atomic.StoreRel(&pp.runqtail, t+1)
        return
    }
    // ★ 가득 참 → 절반을 글로벌 큐로 보냄
    if runqputslow(pp, gp, h, t) {
        return
    }
    goto retry
}
```

256 슬롯이 가득 차면 *절반(128개)을 글로벌 큐로* 한 번에 옮긴다. 자주 일어나지 않게.

### 5. sysmon (모니터 스레드)

```text
sysmon은 P 없이 도는 *특별한 M*. 약 20μs~10ms 주기로:
  ┌────────────────────────────────────────┐
  │ 1. retake(): 너무 오래 도는 P/G를 선점  │
  │    - _Psyscall 상태이고 충분히 오래?    │
  │       → P 떼어내고 다른 M에게 줌         │
  │    - G가 10ms+ 실행 중?                 │
  │       → preemptone() 호출 (SIGURG)      │
  │ 2. netpoll(0): 네트워크 이벤트 체크      │
  │ 3. forcegcperiod 체크 (2분 GC 강제)     │
  │ 4. scavenger 깨우기                     │
  └────────────────────────────────────────┘
```

---

## 💻 실험으로 확인하기

### 실험 1: 무한 루프 — 1.14 이전/이후 차이

```go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func main() {
    runtime.GOMAXPROCS(1) // P 1개로 압박
    go func() {
        for {} // 협력 yield 없음
    }()

    time.Sleep(100 * time.Millisecond)
    fmt.Println("내가 출력되면 비동기 선점 동작!")
    // Go 1.13: 무한 대기 (메인 G가 영원히 못 돔)
    // Go 1.14+: 정상 출력 (sysmon이 강제 선점)
}
```

```bash
$ go version
go version go1.22.0

$ go run main.go
내가 출력되면 비동기 선점 동작!  # 정상

# 비동기 선점 끄기
$ GODEBUG=asyncpreemptoff=1 go run main.go
# (무한 대기 — 1.13 동작)
```

### 실험 2: schedtrace로 fairness 관찰

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    runtime.GOMAXPROCS(2)
    var wg sync.WaitGroup
    for i := 0; i < 4; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            for j := 0; j < 1_000_000_000; j++ {
                if j%100_000_000 == 0 {
                    fmt.Printf("G%d: %d\n", id, j)
                }
            }
        }(i)
    }
    wg.Wait()
}
```

```bash
$ GODEBUG=schedtrace=200 go run main.go
SCHED 0ms: gomaxprocs=2 idleprocs=0 threads=4 ... runqueue=2 [1 0]
SCHED 201ms: gomaxprocs=2 ... runqueue=0 [2 0]  # 글로벌 → 로컬로 이동
G0: 0
G1: 0
G2: 0
G3: 0
# 4개가 골고루 진행됨 (선점 덕분)
```

### 실험 3: Gosched의 효과

```go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func main() {
    runtime.GOMAXPROCS(1)
    go func() {
        for i := 0; i < 5; i++ {
            fmt.Println("A", i)
            runtime.Gosched() // 명시적으로 양보
        }
    }()
    go func() {
        for i := 0; i < 5; i++ {
            fmt.Println("B", i)
            runtime.Gosched()
        }
    }()
    time.Sleep(time.Second)
}
```

```bash
$ go run main.go
A 0
B 0
A 1
B 1
...
# Gosched 없이는 한쪽이 다 끝나고 다음 쪽 (1.14- 동작과 유사)
```

---

## 📊 측정

```text
스케줄 비용 (1.22, x86_64):

  로컬 큐 pop (runqget)        : ~10 ns
  글로벌 큐 pop (락 포함)       : ~50 ns
  비동기 선점 1회 (SIGURG 왕복) : ~5 μs
  schedule() 한 사이클          : ~100 ns
  G 컨텍스트 스위치 (gogo)      : ~100 ns

vs. OS 스레드 컨텍스트 스위치   : ~1500 ns (1.5 μs)

→ Go 고루틴 스위치는 OS 대비 ~10배 빠르다.
  but 비동기 선점은 시그널이라 상대적으로 비싸다.
```

---

## 🤔 트레이드오프

```text
[협력적 + 선점적 하이브리드]:
  ✅ 평시(짧은 G, 잦은 syscall)는 협력적 — 빠르고 싸다
  ✅ 무한 루프, CPU 바운드 G도 진행 못 막음
  ✅ GC STW가 짧게 끝남 (모든 G를 빠르게 멈출 수 있음)
  ❌ 비동기 선점은 시그널 핸들러 → cgo와 충돌 가능
  ❌ asyncPreempt에서 깨어난 G는 PC가 임의 위치 → 디버깅 어려움

[순수 선점적 (OS 스레드)]:
  - 어떤 코드든 멈춤 → 안전, 단순
  - 타임슬라이스 비용 ↑
  - 잠금이 일관 안 됨 (선점이 임의)

[순수 협력적 (1.13 Go, Node.js, Python asyncio)]:
  - 더 가볍고 예측 가능
  - "yield 안 부르면 안 돔" 버그
  - 무한 루프에 취약

언제 무엇이 중요한가:
  - 짧고 많은 G : 협력적 비중↑ (오버헤드 ↓)
  - CPU 바운드 G : 선점적 필요 (fairness)
  - 실시간 응답  : 비동기 선점이 latency 보장
```

---

## 📌 핵심 정리

```text
1. Go는 *협력적 + 선점적* 하이브리드 스케줄러.
2. 함수 prologue의 stack check가 선점 체크를 겸한다 (stackguard0 트릭).
3. Go 1.14+: sysmon이 SIGURG을 보내 *진짜 비동기 선점*.
4. P 로컬 큐 256 슬롯 가득 차면 절반을 글로벌 큐로 dump.
5. 매 61틱마다 글로벌 큐 1개 pop → starvation 방지.

다음 챕터: 한 P가 한가하면 다른 P의 G를 *어떻게 훔치는가* — 워크 스틸링.
```

---

## 🤔 생각해볼 문제

**Q1.** `GODEBUG=asyncpreemptoff=1`로 비동기 선점을 끄고 무한 루프를 돌리면 GC는 어떻게 되는가?

**Q2.** `for { x++ }` 같이 함수 호출이 없는 *순수 inline* 루프에서 stack check 트릭이 동작하는가?

**Q3.** 비동기 선점이 시그널 기반이면, 시그널이 disable된 환경(예: 특정 cgo 구간)에서는 어떻게 되는가?

> 💡 **해설**
>
> **Q1.** GC가 *모든 G를 멈춰야* 시작할 수 있다 (마크 단계 시작 시 STW). 선점이 안 되면 그 무한 루프 G가 멈추지 않아 GC가 무한 대기 → 메모리 OOM. 1.13에서 실제 발생했던 이슈.
>
> **Q2.** **동작 안 한다.** 그래서 1.14 비동기 선점이 필요했다. inline 루프는 prologue가 없으니 협력적 체크가 안 걸린다. 1.14 이후는 SIGURG으로 어디서든 멈춤. 단, 비동기 안전성을 위해 *register safe point*만 사용 — 어셈블리 일부 구간은 여전히 선점 불가.
>
> **Q3.** 비동기 선점이 안 되어 그 구간은 일시적으로 *비선점 영역*. cgo 호출 직전에 `entersyscall`로 P를 떼므로 다른 G들은 영향 없음. cgo 안의 코드가 길면 sysmon이 *_Psyscall이 오래된 P*를 retake할 뿐 그 M 자체는 못 막는다.

---

<div align="center">

**[⬅️ 이전: GMP 모델](./02-gmp-model.md)** | **[다음: 워크 스틸링 ➡️](./04-work-stealing.md)**

</div>
