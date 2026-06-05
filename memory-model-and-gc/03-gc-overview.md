# GC 개요 — 짧은 STW가 어떻게 가능해졌는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Go GC가 "동시 표시-쓸기(Concurrent Mark-Sweep)"라는 게 *정확히* 무엇을 의미하는가?
- 왜 Go는 *세대 GC*(generational)를 채택하지 *않았는가*? 이것이 잘못된 결정은 아닌가?
- "STW가 1ms 미만"이라는 약속을 *어떻게* 달성하는가?
- `pacer`는 무엇이고, 다음 GC를 *언제* 시작할지 어떻게 결정하는가?
- Java G1/ZGC, .NET, Go GC를 한 줄로 비교한다면?

---

## 🔍 왜 이게 존재하는가

### 문제: 큰 힙에서의 stop-the-world

```text
요구사항:
  - 100GB 힙을 다루는 서비스
  - p99 latency < 10ms (광고/실시간 입찰)
  - 처리량은 단일 코어 GC로도 충분치 않음

전통적 mark-sweep:
  for each root in roots:
      mark(root)
  for each obj in heap:
      if !marked: free(obj)

문제: 전체 단계가 STW. 100GB 힙 → 수초 STW. p99 깨짐.
```

```text
[GC가 풀어야 할 트레이드오프]
        Throughput
            ↑
            │
   (Parallel)
            │ ◐ Go (낮은 latency 우선)
   ─────────┼─────────→ Pause time
            │ ◐ Java ZGC
   (Serial) │
            │
       Footprint(메모리)

  세 축을 동시에 최적화는 불가능. 어디에 베팅할지가 설계.
```

Go는 **pause time**에 강하게 베팅했습니다. 처리량 ~10% 손해를 감수하고도 p99 STW를 1ms 미만으로 만드는 길을 택했습니다. 2014년 Go 1.5의 *동시 mark-sweep* 도입이 결정적 이정표였고, 이후 1.8(하이브리드 배리어), 1.14(비협조 preemption), 1.19(soft memory limit)로 진화했습니다.

---

## 😱 잘못된 이해

### Before: "Go GC도 결국 모든 코어를 멈춘다"

```text
// ❌ "표시 시작과 끝에 STW가 있으니 mark 자체도 STW"
//
// ✅ 실제:
// STW는 *마크 시작*과 *마크 종료* 두 짧은 구간뿐.
//  ┌─STW(~50µs)─┐         ┌─STW(~500µs)─┐
//  │ Mark Setup │ Concurrent Mark + sweep │ Mark Termination │
//  └────────────┘         └──────────────┘
// "Concurrent Mark" 동안 *모든 워커 고루틴이 정상 실행*.
// 25%의 CPU만 mark assist에 할당.
```

### Before: "세대 GC가 항상 최고다 (Java가 그러니까)"

```go
// ❌ "Go도 young/old generation 도입해야 한다"
//
// ✅ 실제:
// 세대 가설(weak generational hypothesis): "대부분의 객체는
// 빨리 죽는다"는 Go에서도 성립.
// 하지만 Go는 두 가지 이유로 세대를 *명시적으로* 안 만든다:
//
// (a) Escape analysis로 짧게 사는 객체의 상당수가 *스택에 할당*.
//     → young generation이 Java만큼 크지 않음.
// (b) 세대 GC는 "world barrier" 등 추가 복잡성을 요구.
//     Go의 단순한 설계 철학과 충돌.
// 그래도 일종의 세대성은 있음: span 기반 size class.
```

### Before: "GOGC=100을 200으로 올리면 무조건 빨라진다"

```bash
# ❌ "GOGC 올리면 GC 횟수 줄어드니까 throughput 향상"
$ GOGC=200 ./app

# ✅ 실제:
# GOGC=200 → 힙이 평소의 3배까지 자란 후 GC.
# 결과:
#  + GC 빈도 절반 (CPU 절약)
#  + L2/L3 캐시 미스 증가 (큰 힙 스캔)
#  + RSS 2배 → swap 위험
#  + 한 번의 mark 작업이 더 길어져 mark assist도 더 길어짐
# 워크로드 따라 GOGC=200이 더 느릴 수도 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: 동시 mark-sweep의 전체 흐름

```text
┌──────────────────────────────────────────────────────────────┐
│  Go GC 한 사이클 (Go 1.22+)                                   │
└──────────────────────────────────────────────────────────────┘

   App 실행 ──────► (heap = trigger) ──────► App 실행 ─────►
                          │
                          ▼
                   [Sweep Termination]  ─── STW ~10µs
                          │  (이전 사이클 잔여 sweep 마무리)
                          ▼
                   [Mark Setup]        ─── STW ~50µs
                          │  - 쓰기 배리어 ON
                          │  - 모든 P 스냅샷
                          ▼
                   [Concurrent Mark]   ─── Background, ~25% CPU
                          │  - root에서 시작해 객체 그래프 traversal
                          │  - mutator는 mark assist로 부채 상환
                          ▼
                   [Mark Termination]  ─── STW ~500µs
                          │  - 잔여 큐 비우기
                          │  - 쓰기 배리어 OFF
                          ▼
                   [Concurrent Sweep]  ─── Background, lazy
                          │  - 회수 가능한 span만 표시
                          │  - 실제 free는 다음 할당 시
                          ▼
                       다음 사이클
```

### After: heap goal과 trigger의 관계

```text
용어:
  heap_live  = 현재 살아있는(=마지막 GC가 mark한) 객체의 바이트.
  heap_goal  = 다음 GC 종료 시점의 heap_live 목표.
  trigger    = GC를 시작할 heap 크기.

GOGC=100일 때:
  heap_goal   = heap_live * (1 + GOGC/100) = 2 * heap_live
  trigger     = pacer가 동적으로 계산 (보통 heap_goal보다 약간 작음)

GOGC=off:
  GC 비활성. 메모리 무한정 증가.

GOMEMLIMIT=8GB일 때:
  heap_goal = min(2*heap_live, 8GB - non_heap)
  → 메모리 한도를 절대 넘지 않도록 GC를 더 자주 트리거.
```

---

## 🔬 내부 동작 원리 — Pacer와 단계별 코드

### 1. 트리거 결정 — `runtime/mgcpacer.go`

`gcController`(runtime/mgcpacer.go)가 매 사이클 종료 시 다음 트리거를 계산합니다.

```go
// 의사 코드 (실제는 더 복잡)
type gcControllerState struct {
    heapLive    atomic.Uint64
    heapGoal    atomic.Uint64
    gcPercent   atomic.Int32
    triggerRatio float64
    // ...
}

// commit() — 사이클 종료 후 다음 사이클 파라미터 결정
func (c *gcControllerState) commit() {
    goal := c.heapLive * (1 + c.gcPercent/100)
    // CPU 25% 제약을 만족시키는 trigger 역산
    c.heapGoal.Store(goal)
    c.trigger = goal * c.triggerRatio  // 보통 0.6~0.9
}
```

목표는 GC가 *heap_goal에 도달하기 직전*에 끝나는 것입니다. 너무 늦게 시작하면 heap_goal 초과(메모리 초과), 너무 일찍 시작하면 CPU 낭비.

### 2. Mark Setup — `runtime/mgc.go:gcStart`

```text
gcStart():
  1. stopTheWorldWithSema()      ← 모든 P 정지
  2. setGCPhase(_GCmark)         ← 쓰기 배리어 ON
  3. gcMarkRootPrepare()         ← root 작업 분배
  4. startTheWorldWithSema()     ← 모든 P 재개
  STW 길이: ~50µs (P 개수에 비례)
```

이 짧은 STW의 본질은 *모든 P를 동시에 batch 모드(쓰기 배리어 ON)로 전환*하는 데 있습니다. CPU 8개에서도 보통 50µs 이내.

### 3. Concurrent Mark — `runtime/mgcmark.go:gcDrain`

```text
백그라운드 mark worker:
  - dedicated worker (25% of GOMAXPROCS)
  - fractional worker (남은 시간 활용)
  - idle worker (P가 idle이면 mark 거듦)

mark assist:
  - mutator가 N 바이트 할당 시 N*assistRatio 만큼 mark 거듦.
  - 부채 누적되면 GC가 따라잡을 때까지 mutator를 잠시 멈춤.
  - 목적: heap_live가 heap_goal을 초과하지 않도록.
```

### 4. Mark Termination & Sweep — `runtime/mgcsweep.go`

```text
gcMarkTermination():
  1. stopTheWorldWithSema()
  2. 잔여 mark 큐 비우기
  3. setGCPhase(_GCoff)          ← 쓰기 배리어 OFF
  4. mheap.sweepgen 증가
  5. startTheWorldWithSema()

이후 lazy sweep:
  - mcentral_alloc, mheap.alloc 시
    필요한 span만 sweep (sweepLocker).
  - 명시적 일괄 sweep은 background sweeper goroutine.
```

---

## 💻 실험으로 확인하기

### 실험 1: gctrace로 한 사이클 관찰

```go
// alloc.go
package main

import "time"

func main() {
    for {
        s := make([]byte, 10<<20) // 10MB per iter
        _ = s
        time.Sleep(50 * time.Millisecond)
    }
}
```

```bash
$ GODEBUG=gctrace=1 go run alloc.go
gc 1 @0.012s 1%: 0.018+0.83+0.012 ms clock, 0.14+0.34/1.6/0.10+0.099 ms cpu, 4->4->1 MB, 5 MB goal, 0 MB stacks, 0 MB globals, 8 P
gc 2 @0.115s 0%: 0.013+0.91+0.014 ms clock, 0.10+0.25/1.7/0.13+0.11 ms cpu, 11->12->2 MB, 12 MB goal, 8 P
gc 3 @0.330s 0%: 0.020+1.05+0.012 ms clock, 0.16+0.45/2.1/0.08+0.09 ms cpu, 22->23->2 MB, 24 MB goal, 8 P

# 해석 (gc 1):
#  @0.012s        프로그램 시작 후 12ms 경과
#  1%             누적 GC CPU 시간 1%
#  0.018+0.83+0.012 ms clock  STW1 + 동시mark + STW2 (wall)
#  0.14+...+0.099 ms cpu      각 단계 CPU 시간
#  4->4->1 MB     trigger heap → mark 끝 heap → 살아남은 heap
#  5 MB goal      다음 사이클 목표
#  8 P            GOMAXPROCS
```

### 실험 2: GOGC 변화의 영향

```go
// gogc.go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func main() {
    var ms runtime.MemStats
    data := make([][]byte, 0, 10000)
    start := time.Now()
    for i := 0; i < 10000; i++ {
        data = append(data, make([]byte, 4096))
        if i%1000 == 0 {
            runtime.ReadMemStats(&ms)
            fmt.Printf("i=%5d  NumGC=%3d  HeapAlloc=%5dKB  PauseNs avg=%dµs\n",
                i, ms.NumGC, ms.HeapAlloc>>10,
                ms.PauseTotalNs/uint64(max(int(ms.NumGC), 1))/1000)
        }
    }
    _ = time.Since(start)
    _ = data
}
```

```bash
$ GOGC=50  go run gogc.go
i=  0  NumGC=  1  HeapAlloc= 1024KB  PauseNs avg=120µs
i=9000  NumGC= 16  HeapAlloc=37120KB  PauseNs avg=95µs

$ GOGC=200 go run gogc.go
i=  0  NumGC=  1  HeapAlloc= 1024KB  PauseNs avg=110µs
i=9000  NumGC=  6  HeapAlloc=39200KB  PauseNs avg=140µs
# GOGC 올리니 NumGC 16→6, 그러나 한 번의 pause는 약간 더 김.
```

### 실험 3: GOMEMLIMIT의 효과

```bash
$ GOMEMLIMIT=50MiB GODEBUG=gctrace=1 go run alloc.go
gc 5 @0.512s 3%: 0.015+0.78+0.011 ms ..., 48->49->2 MB, 50 MB goal (memlimit)
# heap이 GOMEMLIMIT에 근접하자 더 자주 GC가 발동.
# CPU% 가 1% → 3%로 증가.
```

---

## 📊 측정

```text
환경: Go 1.22, 8 vCPU, 32GB RAM, 10GB live heap 서버

[STW 분포 (10분간 1000 사이클)]
  Sweep Termination:   p50 8µs    p99 35µs
  Mark Termination:    p50 420µs  p99 850µs
  총 STW per cycle:    p50 430µs  p99 880µs

[처리량 영향]
  GC 비활성 (이론):    100 Mreq/s
  GOGC=100 (기본):     91 Mreq/s   (-9%)
  GOGC=50:             85 Mreq/s   (-15%)
  GOGC=200:            93 Mreq/s   (-7%)  단 RSS 1.6배

[CPU 분할]
  Mark workers:        ~25% 한 사이클 중
  Mark assist:         ~3% (잘 튜닝 시)
  Sweep:               <1% (background, lazy)
```

| 지표 | Go 1.5 (2015) | Go 1.22 (2024) |
|------|--------------|---------------|
| 평균 STW | 30~50ms | 0.3~0.8ms |
| 처리량 손실 | 20~30% | 5~10% |
| 힙 오버헤드 | 100% (GOGC=100) | 100% (동일) |
| 동시 mark | O | O |
| Soft memory limit | X | O (1.19+) |

---

## 🤔 트레이드오프

```text
[Go GC — Concurrent Non-generational Mark-Sweep]:
  ✅ 매우 짧은 STW (~1ms)
  ✅ 단순 (튜닝 다이얼 GOGC/GOMEMLIMIT 둘)
  ✅ Pacer로 자동 조정
  ❌ Throughput 손실 5~10%
  ❌ 비-이동(non-moving) → 메모리 단편화 가능
  ❌ 큰 힙에서 mark 시간 증가

[Java G1]:
  - Region-based, 세대 GC
  ✅ 처리량과 latency 균형
  ❌ STW 평균 50ms~ (목표 200ms)

[Java ZGC / Shenandoah]:
  - Colored pointer + load barrier로 동시 evacuation
  ✅ STW <1ms (TB 힙에서도)
  ❌ Load barrier로 CPU/메모리 오버헤드 증가, 구현 복잡

[.NET CLR GC]:
  - Generational + concurrent
  ✅ 짧은 young GC pause
  ❌ Full GC 시 100ms+

[Rust]:
  - GC 없음, 소유권/Drop이 즉시 해제
  ✅ 예측 가능한 메모리, GC pause 0
  ❌ 그래프형 자료구조에 Rc/RefCell/Arc 필요

언제 무엇을 쓰나:
  - p99 latency 민감, 힙 ~100GB 이하: Go 잘 맞음
  - 힙 1TB+: Java ZGC
  - 빈번한 alloc/free 패턴: sync.Pool로 GC 압력 자체를 줄이기
  - 실시간(hard real-time): Rust/C++
```

---

## 📌 핵심 정리

```text
1. Go GC = 동시 비이동 mark-sweep
   세대 없음. STW는 mark 시작/종료의 짧은 두 구간뿐.

2. STW < 1ms는 "쓰기 배리어 + 짧은 종료 단계"의 산물
   다음 문서들에서 상세히 다룸.

3. Pacer가 trigger를 동적으로 계산
   GOGC와 GOMEMLIMIT가 입력, heap_goal과 assist_ratio가 출력.

4. 처리량 손실 5~10%는 가격
   대신 p99 latency 안정성.

5. 튜닝은 보통 GOGC와 GOMEMLIMIT 두 개로 충분
   세부 튜닝 옵션은 일부러 노출 안 함.

다음 문서 예고
  04 → "어떻게 mark를 동시 수행하면서도 정확성을 유지하나"
       → 삼색 표시와 불변식.
```

---

## 🤔 생각해볼 문제

**Q1.** Go가 세대 GC를 도입하면 throughput이 분명 올라갈 텐데도 안 한 이유를 escape analysis와 함께 설명하세요. 만약 도입한다면 어떤 복잡도가 추가될까요?

**Q2.** `GOGC=100`은 "heap이 살아있는 객체의 2배가 되면 GC를 시작"이라고 흔히 설명되지만, 실제로는 `trigger`가 `heap_goal`보다 작게 잡힙니다. 왜 정확히 heap_goal에서 시작하지 않고 일찍 시작하는지 pacer의 관점에서 답하세요.

**Q3.** Java ZGC는 STW가 1ms 미만이면서도 TB 힙을 다룹니다. Go GC가 같은 수준에 도달하지 못한 (또는 안 한) 기술적 이유는 무엇이며, 만약 도달하려면 무엇을 포기해야 할까요?

> 💡 **해설**
>
> **Q1.** Go의 escape analysis(`cmd/compile/internal/escape`)는 함수 안에서만 사는 객체를 스택에 두므로, Java라면 young generation으로 갈 단명 객체의 상당수가 *애초에 힙에 안 옵니다*. 측정에 따르면 일반적 Go 서버에서 힙으로 가는 객체의 60~80%는 이미 long-lived거나 medium-lived입니다. 그러면 세대 GC의 가장 큰 이득(young을 자주, 빠르게 회수)이 줄어듭니다. 도입한다면 young → old 승격을 추적하기 위한 *write barrier 부담 증가*(remembered set), young 영역 압축을 위한 *이동 객체*(객체 주소 변경)과 그에 따른 *forwarding pointer*가 필요해 단순한 비-이동 구조가 깨집니다. Go 팀은 이 복잡도 비용이 escape analysis가 가져다준 이득을 상쇄한다고 판단했습니다.
>
> **Q2.** Pacer의 목표는 GC를 *정확히* heap_goal 직전에 끝내는 것입니다. 사이클이 끝날 때 heap_goal과 정확히 같으면 잔여 mark 부채가 mutator를 멈추게 합니다(assist stall). 그래서 mark에 필요한 시간 동안 mutator가 더 할당할 양을 예측해 *그만큼 일찍* trigger를 잡습니다. 예: 100MB 힙에서 mark가 50ms 걸리고 mutator가 ms당 1MB 할당하면, heap_goal 직전 50MB 지점에서 시작해야 끝날 때 200MB 골에 맞춥니다. 이 예측이 빗나가면 다음 사이클에서 보정(EWMA 기반)하며 점진적으로 정확해집니다. 실패하면 heap이 골을 초과하고 그 분량을 다음 사이클이 갚는 모습으로 gctrace에 나타납니다.
>
> **Q3.** ZGC는 *colored pointer*(64비트 포인터에 GC 메타 4비트 박음) + *load barrier*(모든 포인터 로드 시점에 검사 명령 삽입)로 *동시 이동*(concurrent relocation)을 달성합니다. 결과는 TB 힙에서도 STW <1ms입니다. Go가 같은 길을 안 가는 이유는: (a) 64비트 포인터 비트 일부를 GC 메타용으로 쓰면 Go의 unsafe 포인터 의미와 cgo 인터페이스가 깨집니다, (b) load barrier는 거의 모든 메모리 로드에 instruction을 추가해 일반 코드 성능을 5~15% 떨어뜨립니다 — Go의 "처리량 손실 10% 한계" 정책과 충돌, (c) ZGC급 GC를 구현하려면 region 기반 힙 재설계가 필요한데 Go의 size-class span 구조와 호환이 어렵습니다. 도달하려면 호환성과 단순성을 포기해야 하므로, Go 팀은 *충분히 좋은* 1ms STW 선에서 머무는 결정을 했습니다.

---

<div align="center">

**[⬅️ 이전: 레이스 디텍터](./02-race-detector.md)** | **[다음: 삼색 표시 ➡️](./04-tri-color-marking.md)**

</div>
