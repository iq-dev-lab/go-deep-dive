# pprof 프로파일링 — 병목을 *데이터로* 특정한다

## 🎯 핵심 질문

1. CPU, heap, goroutine, block, mutex 프로파일은 각각 *무엇*을 샘플링하는가?
2. `runtime/pprof`와 `net/http/pprof`는 어떻게 다르고, 프로덕션에선 어떻게 안전하게 노출하는가?
3. 플레임 그래프에서 *self vs cum*은 어떻게 다르며, hot frame을 어떻게 찾는가?
4. inuse_space vs alloc_space, contention vs delay — 같은 도메인에서도 보는 축이 다른 이유는?
5. pprof는 Java JFR, Linux perf와 어떤 점이 같고 다른가?

---

## 🔍 왜 이게 존재하는가

"느린 것 같다"는 디버깅의 시작점이지, 해결이 아니다. 추측으로 코드를 고치면 *원래도 빠르던 곳*만 더 빨라진다. pprof는 프로그램 실행을 통계적으로 샘플링해서 **시간/메모리/대기**가 어디에 *실제로* 쓰이는지 보여준다.

```go
package main

import (
    "net/http"
    _ "net/http/pprof" // ← 이 한 줄로 /debug/pprof/* 핸들러 등록
    "log"
)

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()

    runServer() // 실제 워크로드
}
```

이제 다른 터미널에서:

```bash
go tool pprof -http=:8080 http://localhost:6060/debug/pprof/profile?seconds=30
```

30초간 CPU 샘플을 수집하고 브라우저에서 플레임 그래프를 본다. 30초 후, "어, JSON encoding이 전체 CPU의 42%네"가 데이터로 나온다.

---

## 😱 잘못된 이해

### 오해 1: "프로파일러는 모든 함수 호출을 추적한다"

아니다. pprof CPU 프로파일은 **100Hz로 SIGPROF 시그널**을 보내 그 순간 PC와 goroutine stack을 캡처한다. tracing이 아니라 sampling. 짧게 끝나는 함수는 안 잡힐 수 있고, 통계적 정확도는 30초 이상 수집해야 신뢰할 만하다.

### 오해 2: "heap 프로파일은 현재 살아있는 메모리만 보여준다"

heap 프로파일에는 네 가지 view가 있다:

- `inuse_space` — 현재 살아있는 바이트 (heap snapshot)
- `inuse_objects` — 현재 살아있는 객체 수
- `alloc_space` — 프로그램 시작 이후 *누적 할당* 바이트
- `alloc_objects` — 누적 할당 객체 수

GC 압력이 문제라면 `alloc_space`나 `alloc_objects`를 본다. 메모리 누수라면 `inuse_space`.

### 오해 3: "block/mutex 프로파일은 기본으로 켜져 있다"

아니다. 명시적으로 활성화해야 한다:

```go
runtime.SetBlockProfileRate(1)       // 모든 blocking 이벤트
runtime.SetMutexProfileFraction(1)   // 모든 mutex 경합
```

비용이 있으니 프로덕션에선 샘플링 rate를 1보다 크게(예: 100 또는 1000) 둔다.

---

## ✨ 올바른 이해와 패턴

### 프로파일 종류와 용도

| 프로파일 | 무엇을 본다 | 활성화 |
|---------|-----------|--------|
| `profile` (CPU) | 100Hz SIGPROF로 hot function 식별 | 기본 |
| `heap` | 할당된 메모리, 누수, GC 압력 | 기본 (512KB마다 샘플) |
| `goroutine` | 모든 살아있는 고루틴의 stack | 기본 |
| `block` | 채널/sync 대기 시간 | `SetBlockProfileRate` |
| `mutex` | mutex 경합 시간 | `SetMutexProfileFraction` |
| `allocs` | heap과 동일하지만 누적 할당 중심 | 기본 |
| `threadcreate` | OS thread 생성 stack | 기본 |
| `trace` | 모든 스케줄링 이벤트 (CPU profile과 다름) | `go tool trace` |

### 안전한 프로덕션 노출

```go
// pprof를 메인 서비스 포트에 노출하면 안 됨 → 별도 admin 포트
go func() {
    mux := http.NewServeMux()
    mux.HandleFunc("/debug/pprof/", pprof.Index)
    mux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
    mux.HandleFunc("/debug/pprof/profile", pprof.Profile)
    mux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
    mux.HandleFunc("/debug/pprof/trace", pprof.Trace)
    log.Fatal(http.ListenAndServe("127.0.0.1:6060", mux)) // localhost only
}()
```

원격 접근이 필요하면 SSH 포워딩 또는 인증 미들웨어를 앞에 둔다.

### 파일 기반 프로파일링 (`runtime/pprof`)

웹 노출 없이 직접 수집:

```go
func main() {
    f, _ := os.Create("cpu.pprof")
    defer f.Close()
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    runWorkload()

    fHeap, _ := os.Create("heap.pprof")
    defer fHeap.Close()
    runtime.GC() // 깔끔한 snapshot을 위해
    pprof.WriteHeapProfile(fHeap)
}
```

### 플레임 그래프 읽기

```text
폭(width)  = 그 frame이 샘플에 나타난 횟수 (cumulative)
높이(height) = 콜 스택 깊이
색            = 의미 없음 (가독성용)

top of frame = leaf 함수 (실제 CPU 소비)
bottom       = main, goroutine 시작점

self  = 본인 코드가 직접 소비한 시간
cum   = 본인 + 본인이 부른 함수 합산
```

"`json.Marshal`이 cum 60%, self 5%"라면 → marshal 자체보다 그 안의 reflection이나 buffer 작업이 진짜 hot.

---

## 🔬 내부 동작 원리

### CPU profile (`runtime/cpuprof.go`)

1. `StartCPUProfile`이 OS에 `setitimer(ITIMER_PROF, 10ms)` 등록
2. 10ms마다 SIGPROF → kernel이 *돌고 있던* 스레드에 deliver
3. 시그널 핸들러가 현재 goroutine의 PC와 stack frame을 unwind해 lock-free ring buffer에 기록
4. 별도 goroutine이 ring buffer를 비워 `io.Writer`로 protobuf 인코딩하여 flush

```text
SIGPROF → handler → walk stack → ring buffer → writer goroutine → pprof file
```

Linux에서는 `perf_event_open` 기반이 아니라 itimer라서 정확도는 100Hz에 묶인다.

### Heap profile (`runtime/mprof.go`)

`runtime.MemProfileRate` 바이트(기본 512KB)마다 *할당 사이트의 stack*을 기록한다. 즉 모든 할당이 아니라 통계적 샘플. `MemProfileRate = 1`로 두면 모든 alloc을 기록하지만 오버헤드가 크다.

각 sample에는 (alloc, free, inuse) 4가지 카운터가 함께 저장되어 GC가 free할 때 inuse가 감소한다.

### Block/Mutex profile

`runtime.SetBlockProfileRate(rate)`는 *rate ns 이상* 블록되면 stack을 기록(확률적). `SetMutexProfileFraction(1/n)`은 1/n 확률로 contention 이벤트를 캡처. 둘 다 lock-free `bucket` hashmap에 누적.

### protobuf 포맷

pprof 파일은 [Google protobuf 스키마](https://github.com/google/pprof/blob/main/proto/profile.proto)로 직렬화된다. 핵심 메시지:

```text
Profile {
  Sample[]     // (location_ids, values[], labels)
  Location[]   // (id, address, line[])
  Function[]   // (id, name, filename)
  Mapping[]    // (binary, offset)
  string_table
}
```

`go tool pprof`는 이 protobuf를 읽어 symbol화하고 시각화한다.

---

## 💻 실험으로 확인하기

### CPU 프로파일

```bash
# 30초 수집 + 인터랙티브
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 웹 UI (플레임 그래프 + graph + top)
go tool pprof -http=:8080 cpu.pprof

# 파일에서 top 10
go tool pprof -top -nodecount=10 cpu.pprof
```

인터랙티브 명령:

```text
(pprof) top10            # self 시간 상위 10
(pprof) top10 -cum       # cumulative 상위 10
(pprof) list jsonMarshal # 함수의 라인별 시간
(pprof) web              # SVG 콜 그래프
(pprof) traces           # raw sample stack 목록
```

### Heap 프로파일

```bash
# inuse (누수 의심)
go tool pprof -http=:8080 -sample_index=inuse_space http://localhost:6060/debug/pprof/heap

# alloc (GC 압력)
go tool pprof -http=:8080 -sample_index=alloc_space http://localhost:6060/debug/pprof/heap
```

### Goroutine 프로파일 (누수 감지)

```bash
# 현재 모든 고루틴의 stack
curl http://localhost:6060/debug/pprof/goroutine?debug=2

# 30초 간격 두 번 떠서 diff
curl -s http://localhost:6060/debug/pprof/goroutine > g1.txt
sleep 30
curl -s http://localhost:6060/debug/pprof/goroutine > g2.txt
diff g1.txt g2.txt
```

같은 stack에 머무는 고루틴이 계속 늘면 누수.

### 벤치마크와 pprof 결합

```bash
go test -bench=BenchmarkHotPath -cpuprofile=cpu.pprof -memprofile=mem.pprof
go tool pprof -http=:8080 cpu.pprof
```

벤치마크 바이너리는 자동으로 symbol이 포함되어 있어 별도 binary 인자가 필요 없다.

---

## 📊 측정

실제 서비스에서 본 예시 (JSON API 서버, RPS 5000):

**Before:**
```text
(pprof) top10 -cum
Showing nodes accounting for 28.5s, 87.4% of 32.6s total
      flat  flat%   sum%        cum   cum%
     0.2s  0.6%   0.6%      14.8s 45.4%  encoding/json.Marshal
     1.1s  3.4%   4.0%       9.3s 28.5%  reflect.Value.Field
     2.4s  7.4%  11.4%       7.2s 22.1%  runtime.mallocgc
     0.8s  2.5%  13.9%       4.1s 12.6%  encoding/json.(*encodeState).reflectValue
```

JSON encoding이 45%. 미리 만든 `MarshalJSON` 핸드코드로 교체:

**After:**
```text
(pprof) top10 -cum
Showing nodes accounting for 12.1s, 78.0% of 15.5s total
      flat  flat%   sum%        cum   cum%
     0.4s  2.6%   2.6%       3.8s 24.5%  app.(*User).MarshalJSON
     0.9s  5.8%   8.4%       2.1s 13.5%  runtime.mallocgc
```

RPS: 5000 → 9200, p99 latency: 38ms → 14ms.

Heap (alloc_space) before/after:

```text
Before: 2.4 GB/s allocated, GC pause p99 = 12ms
After:  0.6 GB/s allocated, GC pause p99 = 2.8ms
```

---

## 🤔 트레이드오프

| 도구 | 특성 | Go pprof와의 비교 |
|------|------|------------------|
| Linux `perf` | 하드웨어 카운터, kernel + user, 매우 저비용 | 더 정확하지만 Go 고루틴 stack을 모름 (DWARF 필요) |
| Java JFR | event 기반, JVM 통합 | 더 풍부한 이벤트(alloc, GC, lock 모두), 단 JVM 종속 |
| Java async-profiler | 비동기 stack sampling | safepoint bias 없음, 매우 정확 |
| Rust `cargo flamegraph` | perf wrapper | perf와 동일한 정밀도 |
| Datadog/Pyroscope (continuous) | 24/7 sampling | pprof 포맷 호환, 시계열 비교 가능 |

**Go pprof의 강점:**
- 표준 라이브러리에 포함, 추가 설치 없음
- protobuf 포맷 표준화 → 도구 생태계 풍부 (pyroscope, parca, polar signals)
- 고루틴 단위 stack을 OS thread를 거치지 않고 직접 캡처

**약점:**
- CPU profile은 100Hz 고정 (perf는 수 kHz 가능)
- safepoint bias 가능성 (Go 1.18+ async preemption으로 완화)
- continuous profiling은 별도 인프라 필요

---

## 📌 핵심 정리

- pprof는 **샘플링** 기반 — 충분히 오래 수집해야 신뢰할 만하다 (CPU 30s, heap은 GC 후).
- 5가지 핵심 프로파일: CPU, heap, goroutine, block, mutex. block/mutex는 명시 활성화.
- heap에는 `inuse` (누수)와 `alloc` (GC 압력) 두 축이 있다.
- 프로덕션 노출은 별도 admin 포트 + localhost binding 또는 인증.
- `runtime/pprof` API로 코드 안에서 직접 수집 가능. 벤치마크와 결합하면 강력.
- 플레임 그래프에서 self는 직접 소비, cum은 누적. hot path 식별의 시작점.
- 핸드 최적화 전에 *반드시* 프로파일로 병목을 확인.

---

## 🤔 생각해볼 문제

**Q1.** heap 프로파일에서 `inuse_space`는 작은데 `alloc_space`가 매우 크다. 어떤 상황인가?

💡 **해설**: 단명(short-lived) 객체가 빠르게 할당되고 GC로 회수되는 패턴. 메모리 누수는 없지만 GC 압력이 크다 — `runtime.GC()` 호출이 잦고 GC pause가 길어진다. 해결: sync.Pool, slice pre-allocation, 인터페이스 박싱 제거.

---

**Q2.** goroutine 프로파일이 1000개의 같은 stack `runtime.gopark → chan receive`를 보여준다. 진단과 대응은?

💡 **해설**: 1000개의 고루틴이 같은 채널을 기다리며 영원히 깨어나지 못하는 누수. sender 측 코드가 close되지 않거나, context cancel을 무시하는 패턴. `pprof goroutine debug=2`로 정확한 stack을 추적해 진입 코드의 lifecycle을 점검. `context.WithCancel`/`select { case <-ctx.Done() }` 추가.

---

**Q3.** mutex 프로파일에서 `sync.(*Mutex).Lock`이 cum 시간 60%를 차지하지만 CPU 프로파일에서는 보이지 않는다. 왜?

💡 **해설**: CPU 프로파일은 *running* 상태만 샘플링한다. mutex contention 시간은 고루틴이 park 상태로 CPU를 쓰지 않으므로 CPU profile에 안 잡힌다. mutex profile에서만 보인다. 두 프로파일은 보완 관계 — wall-clock latency 문제는 mutex/block, CPU 자원 문제는 CPU profile.

---

<div align="center">

**[⬅️ 이전: 인라이닝](./02-inlining.md)** | **[다음: 어셈블리 관찰 ➡️](./04-assembly-inspection.md)**

</div>
