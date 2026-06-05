# 고루틴이란 — OS 스레드가 아닌 런타임 관리 실행 단위

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `go f()` 한 줄이 실제로 어떤 자료구조를 만드는가?
- 왜 Go는 수만 개의 고루틴을 띄울 수 있지만 Java는 수천 스레드에서 죽는가?
- 고루틴의 *시작 스택 2KB*는 어떻게 측정되었고, 어떻게 증명할 수 있는가?
- Kotlin coroutine, Java virtual thread와 고루틴의 *본질적인 차이*는 무엇인가?
- 고루틴이 "가볍다"고 할 때, 정확히 무엇이 가벼운가? (메모리? 생성 시간? 스위치?)

---

## 🔍 왜 이게 존재하는가

### 문제: C10K, 그리고 그 이후

2000년대 초, 한 서버에서 동시에 1만 개의 연결을 처리하는 *C10K 문제*가 등장했다. 전통적 모델은 *연결 하나당 스레드 하나*였다. 하지만 OS 스레드는 비싸다.

```go
// 만약 OS 스레드 1:1로 만들면 어떻게 될까?
// (Java의 platform thread 모델)
for i := 0; i < 100000; i++ {
    go handleConnection(conn) // 만약 이게 진짜 OS 스레드라면?
}
// 결과: ~200GB 메모리 (스레드당 ~2MB 스택) → OOM 즉사
```

```text
OS 스레드 1개의 비용 (Linux x86_64 기준):
  ┌──────────────────────────────────────┐
  │ 커널 스택       : 8KB ~ 16KB           │
  │ 유저 스택       : 2MB (기본 ulimit)    │
  │ TCB (task_struct): ~1KB                │
  │ 컨텍스트 스위치 : 1~3μs (캐시 미스 포함)│
  │ 생성 시간       : 10~100μs             │
  └──────────────────────────────────────┘
  → 10,000개면 20GB+ 메모리, 생성에만 0.1~1초
```

해결책은 *유저 스페이스 스케줄러*다. OS는 모르고, 런타임이 가벼운 실행 단위를 *극소수의 OS 스레드*에 올린다. 이 가벼운 단위가 **고루틴(goroutine)** 이다.

---

## 😱 잘못된 이해

### Before 1: "고루틴은 OS 스레드의 별명이다"

```go
// ❌ 잘못된 이해
// "go func() {}는 pthread_create와 같은 일을 한다"
//
// ✅ 실제:
// go f()는 runtime.newproc()을 호출해 runtime.g 구조체 하나를 만든다.
// 이 g는 P의 로컬 런큐에 들어가고, M(OS 스레드)이 *나중에* 가져와 실행한다.
// OS는 g의 존재를 모른다.
```

### Before 2: "고루틴은 무한히 가볍다"

```go
// ❌ 잘못된 이해
// "고루틴은 공짜다, 1억 개 띄워도 된다"
//
// ✅ 실제:
// 시작 스택 2KB + g 구조체 ~400B = 최소 ~2.5KB/goroutine.
// 100만 개면 2.5GB. 무한하지 않다.
// 게다가 스케줄러 런큐 경합, GC 스캔 비용도 선형 증가.
```

### Before 3: "고루틴 == 코루틴이다"

```go
// ❌ 잘못된 이해
// "Kotlin coroutine, Python asyncio와 같은 거 아닌가?"
//
// ✅ 실제:
// 고루틴은 *stackful*이다. 자기 스택을 가진다.
// Kotlin/Python coroutine은 *stackless* — 컴파일러가 상태기계로 변환.
// → 고루틴은 어디서든 yield 가능, Kotlin coroutine은 suspend 지점만 가능.
```

---

## ✨ 올바른 이해와 패턴

### After: 고루틴 = runtime.g 구조체 + 작은 스택

```text
┌───────────────────────────────────────────────────────┐
│                  하나의 고루틴 (G)                      │
├───────────────────────────────────────────────────────┤
│ runtime.g (~400 bytes)                                │
│   ├─ stack.lo, stack.hi   : 스택 경계                  │
│   ├─ sched (gobuf)        : 저장된 PC/SP 등 레지스터    │
│   ├─ atomicstatus         : _Grunnable/_Grunning/...   │
│   ├─ m                    : 현재 올라탄 M (없으면 nil)  │
│   ├─ goid                 : 고유 ID                    │
│   └─ schedlink            : 런큐 내 다음 g 포인터       │
│                                                       │
│ 스택 (시작 2KB, 필요시 grow)                            │
│   ┌────────────────┐                                  │
│   │  caller frame  │                                  │
│   ├────────────────┤                                  │
│   │  locals        │                                  │
│   └────────────────┘                                  │
└───────────────────────────────────────────────────────┘
```

### After: 올바른 사용

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    const N = 100_000

    before := readMemMB()
    for i := 0; i < N; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            // 짧은 작업
            _ = id * id
        }(i)
    }
    wg.Wait()
    after := readMemMB()

    fmt.Printf("고루틴 %d개, 메모리 증가: %.1f MB (개당 %.0f B)\n",
        N, after-before, (after-before)*1024*1024/float64(N))
    fmt.Printf("현재 고루틴 수: %d\n", runtime.NumGoroutine())
}

func readMemMB() float64 {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    return float64(m.Alloc) / 1024 / 1024
}
```

---

## 🔬 내부 동작 원리 — runtime.g 와 newproc

### 1. `runtime.g` 구조체 (runtime/runtime2.go)

```go
// 실제 Go 1.22 runtime/runtime2.go (발췌)
type g struct {
    stack       stack   // offset 0, 어셈블리가 직접 접근
    stackguard0 uintptr // morestack 비교 대상
    stackguard1 uintptr

    _panic       *_panic
    _defer       *_defer
    m            *m      // 현재 m, 없으면 nil
    sched        gobuf   // 컨텍스트 저장 (pc, sp, bp, g)
    atomicstatus atomic.Uint32
    goid         uint64
    schedlink    guintptr // 런큐 다음 g
    waitsince    int64
    waitreason   waitReason
    preempt      bool    // 선점 요청 플래그
    preemptStop  bool
    preemptShrink bool
    // ... 약 60개 필드
}
```

`g`는 *고루틴의 모든 상태*다. OS는 이 구조체를 모른다.

### 2. `go f()` → `runtime.newproc`

`go f(x)` 한 줄은 컴파일러에 의해 다음으로 변환된다.

```go
// 컴파일러가 생성하는 의사 코드
runtime.newproc(siz, &f, x)
```

```go
// runtime/proc.go (개념적 발췌)
func newproc(fn *funcval) {
    gp := getg()           // 현재 g
    pc := getcallerpc()
    systemstack(func() {
        newg := newproc1(fn, gp, pc) // 새 g 생성 (또는 풀에서 재사용)
        pp := getg().m.p.ptr()
        runqput(pp, newg, true)      // P의 로컬 런큐에 push
        if mainStarted {
            wakep()                  // 필요시 새 M 깨우기
        }
    })
}
```

### 3. 시작 스택은 왜 2KB인가

```go
// runtime/stack.go
const (
    _StackMin = 2048 // 2KB
)
```

역사적으로:
- Go 1.0~1.1: **4KB** 분할 스택(segmented stack)
- Go 1.2: **8KB** (성능 이유)
- Go 1.4+: **8KB** 연속 스택(contiguous stack)
- Go 1.19+: **2KB**로 축소 (대부분 고루틴은 작게 끝나기 때문)

작게 시작해서 필요하면 *2배씩 grow*하는 전략. 자세한 건 6장.

### 4. 생명주기 상태

```text
_Gidle ─────────► _Grunnable ─────► _Grunning ─────► _Gdead
   ↑(처음)            (런큐에서          (M에 올라타       (종료, gFree 풀로)
                       기다림)            실행 중)
                          ▲                  │
                          │                  ▼
                  _Gwaiting ◄────────── (chan/select/syscall)
                  (블록됨)
```

---

## 💻 실험으로 확인하기

### 실험 1: 100만 고루틴 띄워보기

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    done := make(chan struct{})

    const N = 1_000_000
    for i := 0; i < N; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            <-done // 블록되어 계속 살아있음
        }()
    }

    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    fmt.Printf("Goroutines: %d\n", runtime.NumGoroutine())
    fmt.Printf("HeapAlloc:  %.1f MB\n", float64(m.HeapAlloc)/1024/1024)
    fmt.Printf("Sys:        %.1f MB\n", float64(m.Sys)/1024/1024)
    fmt.Printf("StackInuse: %.1f MB\n", float64(m.StackInuse)/1024/1024)

    close(done)
    wg.Wait()
}
```

```bash
$ go run main.go
Goroutines: 1000001
HeapAlloc:  ~520 MB
Sys:        ~2700 MB
StackInuse: ~2050 MB    # 2KB × 100만 ≈ 2GB
```

### 실험 2: schedtrace로 고루틴 보기

```bash
$ GODEBUG=schedtrace=1000 go run main.go
SCHED 0ms: gomaxprocs=8 idleprocs=7 threads=4 spinningthreads=0 idlethreads=1 runqueue=0 [0 0 0 0 0 0 0 0]
SCHED 1003ms: gomaxprocs=8 idleprocs=0 threads=11 spinningthreads=0 idlethreads=2 runqueue=124 [156 142 168 133 149 161 144 152]
```

- `runqueue=124`: 글로벌 큐
- `[156 142 ...]`: 각 P의 로컬 런큐 길이

### 실험 3: Java vs Go (개념)

```bash
# Java (platform thread)
$ java -Xss256k -cp . SpawnThreads 10000
# OutOfMemoryError: unable to create native thread

# Go
$ go run spawn.go 1000000
# 정상 동작, ~2GB 메모리
```

---

## 📊 측정

```text
┌──────────────────┬─────────┬─────────────┬─────────────┬──────────────┐
│ 항목              │ Go gor. │ Java thread │ Java VT     │ Kotlin coro. │
├──────────────────┼─────────┼─────────────┼─────────────┼──────────────┤
│ 시작 스택         │ 2 KB    │ 1 MB        │ ~1 KB(heap) │ N/A (state)  │
│ 생성 시간         │ ~0.4 μs │ ~50 μs      │ ~5 μs       │ ~0.1 μs      │
│ 컨텍스트 스위치   │ ~0.2 μs │ ~1.5 μs     │ ~0.3 μs     │ ~0.05 μs     │
│ 최대 (8GB RAM)    │ ~4M개   │ ~8K개       │ ~수백만     │ ~수천만      │
│ Yield 지점        │ 어디서나│ 어디서나    │ pin 시 제한 │ suspend만    │
│ Stackful?         │ ✅      │ ✅          │ ✅          │ ❌ (FSM)     │
└──────────────────┴─────────┴─────────────┴─────────────┴──────────────┘
```

---

## 🤔 트레이드오프

```text
[Go goroutine]:
  ✅ stackful → 임의 지점에서 블록 가능, 동기 스타일 코드
  ✅ 2KB 시작 → 메모리 효율
  ✅ 런타임이 syscall/네트워크 자동 처리 (netpoller)
  ❌ GC가 모든 g 스택을 스캔 → 고루틴 수↑면 GC 비용↑
  ❌ "leak"이 쉽다 — go 키워드만으로 백그라운드 작업 생성

[Java Virtual Thread (Loom)]:
  ✅ JVM 생태계 그대로
  ✅ Pin 해제되면 carrier thread에서 unmount
  ❌ synchronized 블록에서 pin됨 (개선 중)
  ❌ ThreadLocal 비용

[Kotlin coroutine]:
  ✅ 가장 가볍다 (상태 객체만)
  ✅ structured concurrency 내장
  ❌ suspend fun 색깔 문제 (function coloring)
  ❌ 임의 스택 깊이에서 yield 불가

언제 무엇을 쓰나:
  - 수십만 동시 연결, 동기 API 선호       → Go goroutine
  - 기존 Java 라이브러리, 점진 마이그레이션 → Java VT
  - Android/안드로이드, 명시적 일시정지   → Kotlin coroutine
```

---

## 📌 핵심 정리

```text
1. 고루틴은 OS 스레드가 아닌 runtime.g 구조체 + 스택이다.
2. `go f()`는 newproc → P 로컬 런큐 push. OS는 모른다.
3. 시작 스택 2KB, 필요시 2배씩 grow (6장에서 깊이 다룸).
4. 가볍지만 공짜는 아니다 — 100만 개면 ~2GB.
5. Stackful이라 임의 지점에서 블록/yield 가능 = 동기 스타일 API의 비결.

다음 챕터: 이 g들이 *어떻게 M(OS 스레드)에 올라타는가* — GMP 모델.
```

---

## 🤔 생각해볼 문제

**Q1.** `runtime.NumGoroutine()`이 10만 개라고 나오지만 메모리가 200MB뿐이다. 시작 스택이 2KB라면 200MB / 2KB = 10만으로 맞는데, *이 계산에서 빠진 것*은 무엇인가?

**Q2.** Kotlin coroutine은 *stackless*라서 더 가볍다. 그런데 왜 Go는 더 무거운 *stackful*을 선택했을까?

**Q3.** `go func() { for {} }()` 를 한 번 실행하면 어떤 일이 벌어지는가? (힌트: 1.14 이전과 이후의 차이)

> 💡 **해설**
>
> **Q1.** *g 구조체 자체*(~400B), gobuf, 그리고 *힙 할당*(실험에서 클로저 캡처가 있으면). 또한 `StackInuse`는 가드 페이지를 포함할 수 있다. 100만 g면 g 구조체만 ~400MB.
>
> **Q2.** Go는 *동기 스타일 API*를 목표로 했다. `conn.Read()`가 어디서 호출되든 블록 가능해야 했고, 이는 자기 스택이 필요하다는 뜻. stackless라면 모든 블로킹 함수에 `suspend` 표시가 필요했을 것이다(Kotlin의 function coloring). Go는 더 많은 메모리를 쓰는 대신 *언어가 단순해진다*는 트레이드오프를 택했다.
>
> **Q3.** Go 1.13까지는 *그 고루틴이 영원히 P를 점유*해서 다른 고루틴이 starve되거나 GC가 멈출 수 있었다 (협력적 스케줄링이라 yield 지점이 없으면 못 뺏음). Go 1.14부터 **비동기 선점**이 도입되어 sysmon이 SIGURG을 보내 강제로 중단시킨다. 자세한 건 3장.

---

<div align="center">

**[다음: GMP 모델 ➡️](./02-gmp-model.md)**

</div>
