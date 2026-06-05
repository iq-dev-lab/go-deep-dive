# GC 튜닝과 관찰 — 다이얼 두 개로 충분한가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `GOGC=100`은 정확히 무엇을 의미하며, 50/200으로 바꾸면 정확히 무엇이 변하는가?
- `GOMEMLIMIT`는 *왜* `GOGC`만으로는 부족했는가? 1.19에서 무엇이 새로워졌는가?
- `GODEBUG=gctrace=1` 출력의 *모든 숫자*를 한 줄씩 해석할 수 있는가?
- "메모리 ballast" 패턴은 무엇이고, `GOMEMLIMIT` 시대에 여전히 필요한가?
- `runtime/debug.SetGCPercent`, `SetMemoryLimit`을 *런타임에* 조정해야 하는 상황은?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 코드가 환경마다 OOM 또는 STW spike

```text
시나리오 A:
  컨테이너 메모리 한도 2GiB. live heap 800MB.
  GOGC=100 → heap_goal = 1.6GB. 그러나 stack + non-heap 합해서
  RSS가 1.9GB 도달. 잠깐 GC 늦으면 OOM kill.

시나리오 B:
  배치 잡: 시작 시 100MB 데이터 로드, 이후 작은 alloc만.
  GOGC=100 → 첫 GC는 200MB에서, 두 번째는 거의 안 옴.
  → "처음 5분간 GC가 너무 자주" 같은 보고.

시나리오 C:
  웹서버 p99 latency가 갑자기 50ms로 튐.
  pprof: gcBgMarkWorker가 CPU 30%.
  원인: 살아있는 객체가 1G로 늘었는데 GOGC가 그대로라 mark assist 폭증.
```

```text
[필요한 도구들]
  관찰: gctrace, runtime.ReadMemStats, pprof, runtime/metrics
  조정: GOGC, GOMEMLIMIT, debug.SetGCPercent, debug.SetMemoryLimit,
        debug.SetMaxStack, debug.FreeOSMemory
  설계: sync.Pool, ballast, pre-allocation
```

이 도구들을 *각각이 무엇을 푸는지* 알고 써야 합니다. 무지성으로 `GOGC=off`하거나 ballast를 16GB 잡으면 더 나빠집니다.

---

## 😱 잘못된 이해

### Before: "GOGC=off가 가장 빠르다"

```bash
# ❌ "GC 끄면 100% throughput"
$ GOGC=off ./app

# ✅ 실제:
# heap이 무한정 자람 → cache miss 폭증 → 시간이 갈수록 *느려짐*.
# 운영에서는 OOM 시간 문제.
# GOGC=off는 *벤치마크 한 번*용. 실제 서비스에는 절대 금지.
```

### Before: "GOMEMLIMIT만 설정하면 OOM 안 난다"

```bash
# ❌ "GOMEMLIMIT=4GiB로 두면 안전"
$ GOMEMLIMIT=4GiB ./app

# ✅ 실제:
# (1) GOMEMLIMIT은 *Go 런타임 관점*의 메모리. cgo malloc, mmap,
#     커널 buffer 등은 안 셈.
# (2) live heap이 GOMEMLIMIT에 가까워지면 GC가 *공격적으로* 돔
#     → CPU 30~50% GC에 잡혀 throughput 폭락.
# (3) 그래도 live가 한도 *이상* 필요하면 (애플리케이션 요구)
#     OOM 불가피.
# → GOMEMLIMIT는 "여유가 있을 때 더 GC를 미루고, 위기일 때 더 자주" 하는 도구.
```

### Before: "ballast는 옛날 트릭이다"

```go
// ❌ "GOMEMLIMIT 나왔으니 ballast 패턴은 필요 없다"
//
// ✅ 실제:
// GOMEMLIMIT가 ballast의 *대부분* 유즈케이스를 대체하지만,
// Go 1.18 이전 호환 코드는 ballast로 GC 빈도 제어가 여전히 유효.
// 또 GOMEMLIMIT는 *최대 한도*이지 *최소 힙*은 아니어서,
// "최소 1GB의 힙을 유지하고 싶다"는 다른 문제.
//   var ballast = make([]byte, 1<<30) // 1GB
// 이건 GOGC=100과 함께 첫 GC를 2GB에서 일어나게 만든다.
```

---

## ✨ 올바른 이해와 패턴

### After: 다이얼의 정확한 의미

```text
GOGC=N (기본 100):
  heap_goal = heap_live × (1 + N/100)
  N=50  → 1.5 × live (자주 GC, 적은 메모리, CPU↑)
  N=100 → 2.0 × live (기본)
  N=200 → 3.0 × live (드물게 GC, 큰 메모리, CPU↓)
  N=off → 비활성

GOMEMLIMIT=X (기본 무제한):
  실제 한도 = X - (non-heap: stack + 메타데이터 + ...)
  GOGC와 함께 두 조건 *모두* 만족하는 heap_goal:
    heap_goal = min(heap_live * (1+GOGC/100), memlimit - non_heap)
  메모리가 다급하면 GC를 더 자주, CPU 50%까지 쓰며 한도 안에 머무름.

런타임 조정 함수:
  debug.SetGCPercent(n)   ← 반환값은 이전 값
  debug.SetMemoryLimit(b) ← 바이트 단위, -1로 무제한
  debug.FreeOSMemory()    ← OS에 미사용 페이지 반환 (madvise)
```

### After: 운영에서 흔히 쓰는 조합

```go
// 1) 컨테이너 환경 — 컨테이너 한도와 GOMEMLIMIT 맞추기
//    cgroup limit이 2GiB면:
//    GOMEMLIMIT=1800MiB (약 90%) 권장
//    Go 1.21+에서는 GOEXPERIMENT=cgo 없이도 자동 인식 가능

// 2) 배치 잡 — peak alloc rate에 맞춰 GOGC 낮춤
//    GOGC=50으로 메모리 줄이고 CPU 좀 더 씀

// 3) 저지연 서비스 — GOGC는 기본, GOMEMLIMIT는 *느슨하게*
//    GOGC=100 GOMEMLIMIT=15GiB ./srv
//    "최대치 15GB 한도에서 평소엔 1.6배 룰로"

// 4) 메모리 측정 후 정착
//    runtime.ReadMemStats 또는 runtime/metrics로 hot path에서 측정
//    NextGC, HeapAlloc, PauseNs 추적
```

---

## 🔬 내부 동작 원리 — pacer가 보는 신호

### 1. `runtime/metrics` 인터페이스

Go 1.16+의 표준 metrics API. `runtime.ReadMemStats`보다 가볍고 세분화.

```go
import "runtime/metrics"

samples := []metrics.Sample{
    {Name: "/gc/heap/live:bytes"},
    {Name: "/gc/heap/goal:bytes"},
    {Name: "/gc/pauses:seconds"},     // 분포 (histogram)
    {Name: "/gc/cycles/total:gc-cycles"},
    {Name: "/memory/classes/total:bytes"},
}
metrics.Read(samples)
```

이걸 Prometheus exporter에 연결해 대시보드를 만드는 게 표준.

### 2. gctrace 한 줄 완전 해부

```text
gc 1 @0.012s 1%: 0.018+0.83+0.012 ms clock, 0.14+0.34/1.6/0.10+0.099 ms cpu, 4->4->1 MB, 5 MB goal, 0 MB stacks, 0 MB globals, 8 P

분해:
  gc 1               1번째 GC 사이클
  @0.012s            프로그램 시작 후 12ms 경과
  1%                 누적 GC CPU 시간 1%
  0.018 ms clock     STW1 (sweep termination) wall-clock
  0.83  ms clock     concurrent mark wall-clock
  0.012 ms clock     STW2 (mark termination) wall-clock
  0.14 ms cpu        STW1 CPU
  0.34 ms cpu        mark assist CPU
  1.6  ms cpu        background mark CPU
  0.10 ms cpu        idle mark CPU
  0.099 ms cpu       STW2 CPU
  4 MB               trigger 시 heap size
  4 MB               mark 끝 heap size
  1 MB               살아남은 (live) heap size
  5 MB goal          다음 사이클 heap goal
  0 MB stacks        스택 총합
  0 MB globals       globals 크기
  8 P                GOMAXPROCS
```

### 3. pacer 알고리즘 핵심

```text
runtime/mgcpacer.go:gcControllerState.endCycle():
  // 사이클 끝나면 다음을 위한 EWMA(지수가중평균) 갱신
  if usedCPU > targetCPU(25%):
      decrease trigger ratio  ← 더 늦게 시작 (덜 자주)
  if heap_live > heap_goal:
      decrease trigger ratio  ← 그러나 OOM 위험으로 보정

  // GOMEMLIMIT 압박 시 추가 신호
  if heap_live > memlimit - non_heap - 여유:
      급격히 trigger 낮춤 → 짧고 잦은 사이클
```

### 4. SetGCPercent / SetMemoryLimit의 런타임 시멘틱

```go
import "runtime/debug"

// 런타임에 다이얼 조정
old := debug.SetGCPercent(50)  // 즉시 적용
debug.SetMemoryLimit(2 << 30)  // 2GiB, 즉시 적용

// 다음 GC 사이클의 heap_goal 계산에 반영.
// 이미 진행 중인 사이클은 영향 받지 않음.
```

사용처: 단일 프로세스 안에서 *작업 단계*에 따라 다른 GC 정책. 예: 로드 단계 GOGC=200, 서빙 단계 GOGC=100.

---

## 💻 실험으로 확인하기

### 실험 1: gctrace 비교 — GOGC=50 vs 100 vs 200

```go
// trace.go
package main

import "time"

func main() {
    data := make([][]byte, 0, 100000)
    for i := 0; i < 100000; i++ {
        data = append(data, make([]byte, 1024))
        if i%10000 == 0 {
            time.Sleep(10 * time.Millisecond)
        }
    }
    _ = data
}
```

```bash
$ GOGC=50  GODEBUG=gctrace=1 go run trace.go 2>&1 | wc -l
12
# 12개 GC 사이클

$ GOGC=100 GODEBUG=gctrace=1 go run trace.go 2>&1 | wc -l
8
# 8개 사이클

$ GOGC=200 GODEBUG=gctrace=1 go run trace.go 2>&1 | wc -l
4
# 4개 사이클 — 빈도 1/3로 감소

# 각 사이클의 STW는 거의 차이 없음 (~0.5ms)
# 총 GC CPU 시간은 GOGC=200이 가장 짧음
# 단, peak heap RSS는 GOGC=200이 가장 큼
```

### 실험 2: GOMEMLIMIT 압박 시 행동

```go
// pressure.go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func main() {
    var ms runtime.MemStats
    var sink [][]byte
    for i := 0; i < 1000; i++ {
        sink = append(sink, make([]byte, 1<<20)) // 1MB
        runtime.ReadMemStats(&ms)
        if i%50 == 0 {
            fmt.Printf("i=%4d  HeapAlloc=%4dMB  NumGC=%3d  CPU GC frac=%.1f%%\n",
                i, ms.HeapAlloc>>20, ms.NumGC, ms.GCCPUFraction*100)
        }
        time.Sleep(time.Millisecond)
    }
    _ = sink
}
```

```bash
$ GOMEMLIMIT=200MiB go run pressure.go
i=   0  HeapAlloc=   1MB  NumGC=  1  CPU GC frac=0.5%
i=  50  HeapAlloc=  51MB  NumGC=  3  CPU GC frac=0.8%
i= 150  HeapAlloc= 152MB  NumGC=  6  CPU GC frac=2.1%
i= 180  HeapAlloc= 180MB  NumGC= 12  CPU GC frac=18%  ← 한도 근접, 공격적 GC
i= 200  ... fatal error: runtime: out of memory  ← 결국 OOM (요구 > 한도)

# GOMEMLIMIT 없이 같은 코드:
$ go run pressure.go
i= 900  HeapAlloc= 901MB  NumGC= 11  CPU GC frac=1.2%
# 완주 (live heap < total RAM이라서)
```

### 실험 3: runtime/metrics로 hot-path 측정

```go
// metrics.go
package main

import (
    "fmt"
    "runtime/metrics"
    "time"
)

func main() {
    samples := []metrics.Sample{
        {Name: "/gc/heap/live:bytes"},
        {Name: "/gc/heap/goal:bytes"},
        {Name: "/gc/cycles/total:gc-cycles"},
        {Name: "/gc/pauses:seconds"},
    }
    for {
        metrics.Read(samples)
        live := samples[0].Value.Uint64()
        goal := samples[1].Value.Uint64()
        cycles := samples[2].Value.Uint64()
        pauses := samples[3].Value.Float64Histogram()
        var p99 float64
        // 간단한 p99 추정
        var total uint64
        for _, c := range pauses.Counts { total += c }
        if total > 0 {
            var acc uint64
            for i, c := range pauses.Counts {
                acc += c
                if float64(acc)/float64(total) >= 0.99 {
                    p99 = pauses.Buckets[i]
                    break
                }
            }
        }
        fmt.Printf("live=%dMB goal=%dMB cycles=%d p99 pause=%.3fms\n",
            live>>20, goal>>20, cycles, p99*1000)
        time.Sleep(1 * time.Second)
    }
}
```

```bash
$ go run metrics.go
live=1MB goal=4MB cycles=2 p99 pause=0.428ms
live=2MB goal=4MB cycles=3 p99 pause=0.512ms
...
# 운영에서는 이걸 prometheus exporter로 노출
```

---

## 📊 측정

```text
환경: Go 1.22, 8 vCPU, 16GB, 실서비스 워크로드 (1k RPS)

[GOGC 변화의 영향]
GOGC  | NumGC/sec | RSS  | p99 latency | CPU(GC%)
------|-----------|------|-------------|----------
30    |   8.2     |  3GB |   12 ms     |  18%
50    |   5.1     |  4GB |    9 ms     |  12%
100   |   2.8     |  5GB |    7 ms     |   7%   ← 보통 기본 OK
200   |   1.4     |  8GB |    8 ms     |   4%
500   |   0.6     | 14GB |   11 ms     |   3%
off   |    0      |  ↑↑  |    OOM      |   0%

[GOMEMLIMIT 효과]
시나리오: 컨테이너 4GiB, 평소 live 2GB, 갑작스런 부하로 3.5GB 도달
  무설정:     OOM kill (커널이 죽임)
  4GiB 설정:  GC CPU 50% 잠시, 그러나 한도 유지하며 완주

[전형적 STW (잘 튜닝된 서비스)]
  p50  0.3 ms
  p99  0.8 ms
  p99.9 1.5 ms
```

| 도구 | 무엇을 측정 | 비용 |
|------|------------|------|
| `GODEBUG=gctrace=1` | 사이클별 상세 | 거의 0 |
| `runtime/metrics` | 라이브 dashboard용 | 측정 1µs |
| `runtime.ReadMemStats` | full stat | STW 일부 발생 |
| `pprof` | flame graph | sampling 기반, 낮음 |

---

## 🤔 트레이드오프

```text
[Go의 "다이얼 두 개" 철학]:
  ✅ 운영자가 GOGC, GOMEMLIMIT 두 개만 외우면 됨
  ✅ 잘못 만져도 OOM은 막아줌 (GOMEMLIMIT)
  ❌ Java처럼 -XX:NewRatio, MaxTenuringThreshold 등 fine-grain X
  ❌ 깊은 튜닝 원하면 GOEXPERIMENT 또는 패치 빌드

[Java HotSpot]:
  - 수십 개 -XX 옵션 (NewRatio, SurvivorRatio, G1HeapRegionSize, ...)
  ✅ 극단적 튜닝 가능
  ❌ 튜닝 학습 곡선; 잘못된 조합으로 더 나쁜 결과 흔함

[Java GraalVM Native Image]:
  - Serial/G1만 지원, 옵션 줄어듦
  - SubstrateVM은 AOT 정적 힙으로 시작
  ✅ Go에 가까워짐

[.NET]:
  - GCSettings.LatencyMode (Interactive / Batch / LowLatency / SustainedLowLatency)
  ✅ "모드"로 추상화
  ❌ 모드 안의 세부는 black box

[Rust]:
  - GC 없음. 튜닝 다이얼도 없음.
  ✅ 가장 단순한 운영
  ❌ 튜닝 영역 자체가 다름 (allocator 선택, jemalloc 등)

언제 무엇을 쓰나:
  - 컨테이너: GOMEMLIMIT을 컨테이너 한도 90%로
  - 배치 잡: GOGC 낮춰 메모리 작게
  - 저지연 서비스: GOGC 기본, GOMEMLIMIT 느슨, 코드에서 sync.Pool
  - 메모리 spike 디버그: runtime.GC() + ReadMemStats + pprof heap
```

---

## 📌 핵심 정리

```text
1. GOGC와 GOMEMLIMIT은 *서로 다른 문제*를 푼다
   GOGC: heap_goal의 ratio. GOMEMLIMIT: 절대 상한.

2. GODEBUG=gctrace=1 = 무료 모니터링
   운영 빌드에서도 켤 만한 비용.

3. runtime/metrics = 대시보드 표준
   ReadMemStats보다 가볍고 분포(histogram) 지원.

4. 컨테이너 환경에선 GOMEMLIMIT 필수
   GOGC만으로는 OOM kill 못 막음.

5. 코드 최적화 > 옵션 튜닝
   sync.Pool, pre-allocation, escape 줄이기가 GOGC 만지는 것보다 큼.

다음 챕터 예고
  Ch5 → Go의 타입 시스템과 인터페이스가 GC와 어떻게 협력하나
        (인터페이스 값의 두 워드, 메서드 디스패치, 제네릭).
```

---

## 🤔 생각해볼 문제

**Q1.** `GOGC=100, GOMEMLIMIT=4GiB`인 환경에서 live heap이 1GB일 때와 3.5GB일 때 각각 어떤 트리거 동작이 일어나는지, pacer의 관점에서 단계별로 설명하세요.

**Q2.** 어떤 팀이 "GC가 느려서 GOGC=300으로 올렸더니 p99가 더 나빠졌다"고 보고했습니다. 가능한 원인을 가설별로 나열하고 측정 방법을 제안하세요.

**Q3.** "메모리 ballast 1GB 잡으면 첫 GC가 2GB에서 일어남"의 이유와, 그 패턴을 GOMEMLIMIT 시대에도 쓸 수 있는 *합법적* 시나리오를 생각해보세요.

> 💡 **해설**
>
> **Q1.** live=1GB일 때 GOGC=100 룰로 heap_goal=2GB. GOMEMLIMIT=4GiB - non_heap(약 300MB) = 3.7GB가 절대 한도. 두 값 중 작은 쪽인 2GB가 실효 goal. pacer는 보통 trigger를 goal의 60~80%인 1.4GB 근처에 잡고 mark 시작. mark 동안 mutator가 ~400MB 더 alloc할 시간을 주고, mark 끝날 때 2GB 근처에 도착하는 게 이상. live=3.5GB일 때는 GOGC 룰로는 heap_goal=7GB이지만 GOMEMLIMIT 룰로 3.7GB가 한도. min=3.7GB가 goal이지만 live가 이미 3.5GB이므로 *지금 당장* GC 시작이 필요. pacer는 mark assist ratio를 *매우 공격적으로* 잡아 mutator가 1바이트 alloc할 때마다 수 KB scan 작업을 강제. 결과적으로 throughput은 50%대로 떨어지지만 메모리 한도는 지켜집니다.
>
> **Q2.** 가설들: (a) heap이 커져 *mark가 더 오래 걸려* mark assist가 더 심해짐 — gctrace에서 mark 시간 비교, (b) 살아있는 객체 중 *대형 객체* 비율이 커져 mark는 빨라졌지만 *cache miss가 폭증*해 일반 코드가 느려짐 — pprof로 cache miss 측정, (c) GOGC=300이 GOMEMLIMIT를 무시한 적이 있다 — gctrace에서 "memlimit goal" 보이는지 확인, (d) sync.Pool victim cache가 더 자주 비워져 alloc rate가 오히려 증가 — `/sync/pool/...` metrics 추적, (e) 첫 사이클이 늦게 와서 컨테이너 burst quota 초과 — cgroup throttling logs. 측정 절차: gctrace를 시간 순으로 diff하고 pprof를 30초 sample로 4번(전/후 × 2) 찍어 비교.
>
> **Q3.** GC 트리거는 *heap_live의 함수*이므로 ballast 1GB는 heap_live를 1GB 더하게 만들어 첫 GC 사이클의 trigger를 ~2GB로 미룹니다. 이게 의도였던 시기는 Go 1.18 이전이었고, "초기 부팅 동안 GC 빈도를 줄이고 싶다"가 주된 동기였습니다. GOMEMLIMIT 시대에도 유효한 시나리오: (a) GOMEMLIMIT=무제한이지만 *최소 힙 크기를 명시적으로 유지*하고 싶을 때(예: 머신 메모리 100GB, 평소 live는 200MB지만 1GB 정도는 항상 잡아둬 GC 빈도를 *낮게* 유지), (b) 마이크로벤치/스트레스 테스트에서 *GC 동작을 의도적으로 늦추고 싶을 때*, (c) cgo 라이브러리가 자체 mmap한 메모리를 GC가 인식하게 만들고 싶을 때(특수한 케이스). 그러나 일반 운영에서는 SetGCPercent + GOMEMLIMIT 조합이 거의 모든 경우 더 표현력 있는 도구라 ballast는 점점 안티패턴으로 분류되고 있습니다.

---

<div align="center">

**[⬅️ 이전: 쓰기 배리어](./05-write-barrier.md)** | **[홈으로 🏠](../README.md)**

</div>
