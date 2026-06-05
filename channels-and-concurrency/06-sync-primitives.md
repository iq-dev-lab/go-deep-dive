# 동기화 프리미티브 — sync.Mutex와 친구들

> "Share by communicating은 슬로건이고, 카운터 보호에는 Mutex가 맞다."

---

## 🎯 핵심 질문

1. `sync.Mutex`는 단순한 OS 락 래퍼인가, 아니면 자체 상태 머신인가?
2. 왜 Go 1.9에서 *기아 방지 모드(starvation mode)*가 추가됐는가?
3. `RWMutex`는 *항상* Mutex보다 빠른가? 언제 더 느린가?
4. `sync.Once`의 `Do`가 "정확히 한 번"을 보장하는 메커니즘은?
5. "Don't communicate by sharing memory; share memory by communicating"이 *모든 경우*에 맞는가?

---

## 🔍 왜 이게 존재하는가

채널이 만능 같지만 *카운터, 풀, 공유 상태 보호* 등 일부 시나리오는 락이 훨씬 자연스럽고 빠르다.

```go
// 카운터: 채널로 구현하면 우스꽝스러움
var mu sync.Mutex
var count int
func inc() { mu.Lock(); count++; mu.Unlock() }

// vs 채널 — 가능하지만 5배 느리고 복잡
ops := make(chan func())
go func() {
    count := 0
    for op := range ops { op(); _ = count }
}()
ops <- func() { count++ }  // ???
```

Go의 실용주의: `sync` 패키지에 **Mutex, RWMutex, WaitGroup, Once, Cond, Pool, Map** 제공. 각각은 채널로 못 할 게 없지만 *훨씬 효율적이고 의도가 명확*하다.

요구사항:
- 카운터/상태 보호 (Mutex)
- 다독자/단일 작가 (RWMutex)
- N개 작업 종료 대기 (WaitGroup)
- 초기화 정확히 한 번 (Once)
- 조건 변수 (Cond)
- 임시 객체 재사용 (Pool)

---

## 😱 잘못된 이해

### Before 1: "Mutex는 OS pthread_mutex 같은 것"

```go
// 멘탈 모델: Mutex.Lock()은 시스템 콜
// 실제: Mutex는 user-space 상태 머신, 경합 없을 땐 CAS 한 번
```

`sync.Mutex` 무경합 lock은 ~25ns. OS 호출(~수 μs)에 비해 100배 빠르다. 경합이 있을 때만 `runtime.semacquire` → futex로 OS 대기.

### Before 2: "RWMutex는 항상 더 동시성에 좋다"

```go
var rwmu sync.RWMutex
var data map[string]int

// 읽기가 많다고 RWMutex 사용
func get(k string) int {
    rwmu.RLock()
    defer rwmu.RUnlock()
    return data[k]
}
```

문제: (1) RWMutex 자체가 Mutex보다 무겁다 — 내부에 여러 카운터와 두 개의 세마포어, (2) RLock/RUnlock도 동기화 비용, (3) 짧은 임계 구역엔 RWMutex 오버헤드가 락 시간보다 큼. 대안: `atomic.Value`, `sync.Map`, copy-on-write.

### Before 3: "채널만 쓰면 락 없는 깔끔한 Go 코드"

```go
// 카운터를 채널로
func counter() chan int { ... }
```

채널은 *데이터 흐름*에 좋고, *공유 상태 보호*엔 락이 좋다. Rob Pike도 "use whichever is most expressive"라고 했다. 슬로건은 *기본 사상*이지 절대 규칙이 아니다.

---

## ✨ 올바른 이해와 패턴

### Mutex 사용 원칙

```go
type Counter struct {
    mu sync.Mutex
    n  int                  // ★ mu가 보호하는 필드를 mu 바로 아래 그룹화
}
func (c *Counter) Inc()  { c.mu.Lock(); c.n++; c.mu.Unlock() }
func (c *Counter) Get() int { c.mu.Lock(); defer c.mu.Unlock(); return c.n }
```

원칙:
1. **`mu` 옆에 보호 필드 묶기** — 어떤 필드가 어떤 락 아래인지 자명하게.
2. **임계 구역 최소화** — Lock 안에서 I/O, 시스템 콜 금지.
3. **`defer Unlock`** — early return이 있으면 항상.
4. **재진입 불가** — Go Mutex는 reentrant 아님. 같은 G가 두 번 Lock하면 데드락.
5. **복사 금지** — `go vet`이 잡아주지만 의식적으로.

### RWMutex 적용 조건

다음 *모두* 만족할 때:
- 임계 구역이 *상대적으로 길다* (수 μs 이상)
- 읽기:쓰기 비율이 *10:1 이상*
- 읽기들이 서로 정말 *독립적*으로 진행되어야 함

```go
var rwmu sync.RWMutex
var config *Config       // 큰 구조체

func GetConfig() *Config { rwmu.RLock(); defer rwmu.RUnlock(); return config }
func SetConfig(c *Config) { rwmu.Lock(); defer rwmu.Unlock(); config = c }
```

위 패턴은 더 좋게: `atomic.Pointer[Config]`. Get은 락 없이 atomic load, Set은 atomic store. RWMutex보다 빠름.

### WaitGroup

```go
var wg sync.WaitGroup
for _, u := range urls {
    wg.Add(1)
    go func(u string) {
        defer wg.Done()
        fetch(u)
    }(u)
}
wg.Wait()
```

함정: `wg.Add(1)`은 **고루틴 시작 전 호출**. 루프 안에서 `go` 다음에 부르면 race.

### Once

```go
var (
    once     sync.Once
    instance *Service
)
func GetService() *Service {
    once.Do(func() { instance = newService() })
    return instance
}
```

`Do`의 핵심: 함수가 panic 해도 *시도한 것으로 간주*. 다음 호출은 다시 시도 안 함. 그래서 초기화 함수에서 에러를 별도 처리해야 함.

### Cond — 거의 안 씀, 그러나 알 가치

```go
type Queue struct {
    mu   sync.Mutex
    cond *sync.Cond
    items []int
}

func (q *Queue) Push(v int) {
    q.mu.Lock()
    q.items = append(q.items, v)
    q.cond.Signal()       // 한 명 깨움 (Broadcast는 전원)
    q.mu.Unlock()
}

func (q *Queue) Pop() int {
    q.mu.Lock()
    for len(q.items) == 0 { q.cond.Wait() }   // Wait는 락 풀고 잠듦 → 깨우면 다시 락 잡음
    v := q.items[0]; q.items = q.items[1:]
    q.mu.Unlock()
    return v
}
```

Cond는 *채널로 거의 모두 대체 가능*하지만, "여러 조건에서 같은 락을 공유"하는 경우엔 여전히 유용.

### Pool — GC 압력 줄이기

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}
func use() {
    b := bufPool.Get().(*bytes.Buffer)
    defer bufPool.Put(b)
    b.Reset()
    ...
}
```

주의: Pool 객체는 GC 사이에 *임의로 비워질 수 있다*. 영속성 보장 안 됨. 적합한 용도: 짧은 수명의 큰 임시 객체.

---

## 🔬 내부 동작 원리

### sync.Mutex 상태 머신

```go
// runtime/sema.go 와 sync/mutex.go (요약)
type Mutex struct {
    state int32      // 3비트 플래그 + 대기자 수
    sema  uint32     // 세마포어 ID
}

const (
    mutexLocked      = 1 << 0   // bit 0: 잠겨있음
    mutexWoken       = 1 << 1   // bit 1: 누가 깨어났다
    mutexStarving    = 1 << 2   // bit 2: 기아 모드
    mutexWaiterShift = 3        // bits 3+: 대기자 수
)
```

**잠금 시도 (lockSlow 핵심 로직)**:

```go
// 1) Fast path: 무경합 — CAS 한 번
if atomic.CompareAndSwapInt32(&m.state, 0, mutexLocked) { return }

// 2) Slow path: 경합
// 2a) Spin: 짧은 임계 구역이면 스핀하는 게 sleep보다 싸다
//     단, 멀티코어이고 spinCount < activeSpin(4)일 때만
// 2b) 그래도 못 잡으면 mutexWaiterShift로 대기자 수 +1, mutexLocked 설정 시도
// 2c) 실패하면 runtime_SemacquireMutex로 OS 세마포어 대기 (futex)

// 깨어났을 때:
//   normal 모드: 새로 도착한 다른 G와 경쟁 (FIFO 아님 — 처리량 우선)
//   starving 모드: 대기 시간이 1ms 넘으면 진입. 다음 unlock 시 직접 핸드오프
```

**Normal vs Starvation 모드**:
- Normal: 새 도착자가 *큐에 줄 선 G보다 자주 락을 채감*. 캐시 친화적, 처리량↑.
- Starvation: 1ms 넘게 기다린 G가 있으면 진입. unlock 시 *그 G에 직접 락 넘김*. 공정성 보장. 1.9 이전엔 normal만 있어 *기아*가 실제 발생했다.

### sync.RWMutex 구조

```go
type RWMutex struct {
    w           Mutex        // writer가 잡는 락
    writerSem   uint32       // writer가 대기하는 세마포어
    readerSem   uint32       // reader가 대기하는 세마포어
    readerCount atomic.Int32 // 현재 활성 reader 수 (음수면 writer 대기 중)
    readerWait  atomic.Int32 // writer가 기다리는 reader 수
}
```

- `RLock`: readerCount++. 음수면(=writer 대기 중) readerSem에서 대기.
- `Lock`: w.Lock으로 다른 writer 배제, readerCount에 -rwmutexMaxReaders를 더해 새 reader 차단. 현재 reader가 0될 때까지 writerSem 대기.
- `RUnlock`: readerCount--. 음수가 되면 writer를 깨움.
- `Unlock`: readerCount에 +rwmutexMaxReaders, 차단됐던 reader들 깨움.

특이점: **writer가 한 명 대기 중이면 새 reader도 차단**. 이는 writer 기아 방지. 그래서 RWMutex는 writer가 자주 끼어들면 reader 처리량이 급락.

### sync.Once

```go
type Once struct {
    done atomic.Uint32     // 0 또는 1
    m    Mutex
}

func (o *Once) Do(f func()) {
    if o.done.Load() == 0 { o.doSlow(f) }
}

func (o *Once) doSlow(f func()) {
    o.m.Lock()
    defer o.m.Unlock()
    if o.done.Load() == 0 {
        defer o.done.Store(1)   // ★ panic 해도 done=1 → 다시 안 시도
        f()
    }
}
```

이중 검사 락(double-checked locking) — atomic load로 fast path, 락 안에서 한 번 더 검사. `done`은 `f()` *완료 후*에야 1이 되어, 다른 G가 do 중에 fast path에서 빠져나가 *부분 초기화된 객체*를 보는 것을 막는다.

### WaitGroup

```go
type WaitGroup struct {
    state atomic.Uint64    // 상위 32비트: 카운터, 하위 32비트: waiter 수
    sema  uint32
}

func (wg *WaitGroup) Add(delta int) {
    state := wg.state.Add(uint64(delta) << 32)
    v := int32(state >> 32)
    w := uint32(state)
    if v < 0 { panic("negative WaitGroup counter") }
    if v > 0 || w == 0 { return }       // 아직 작업 남았거나 대기자 없음
    // 카운터가 0이고 대기자가 있다 — 모두 깨우기
    wg.state.Store(0)
    for ; w != 0; w-- { runtime_Semrelease(&wg.sema, false, 0) }
}
```

64비트 state 하나로 *카운터와 waiter 수*를 동시 관리. CAS 한 번에 두 값 갱신.

---

## 💻 실험으로 확인하기

### 실험 1: race 감지

```go
var n int
func main() {
    for i := 0; i < 100; i++ { go func() { n++ }() }
    time.Sleep(time.Millisecond)
    fmt.Println(n)
}
// go run -race main.go
// → WARNING: DATA RACE
```

### 실험 2: Mutex vs 채널 카운터 벤치마크

```go
type mc struct{ mu sync.Mutex; n int }
func (m *mc) Inc() { m.mu.Lock(); m.n++; m.mu.Unlock() }

type cc struct{ ch chan struct{} }  // 채널로 같은 일
func newCC() *cc {
    c := &cc{ch: make(chan struct{})}
    go func() { n := 0; for range c.ch { n++ } }()
    return c
}
func (c *cc) Inc() { c.ch <- struct{}{} }

// 결과 (16 코어, 16 G 동시 inc, 1M회):
//   Mutex:    180 ms
//   Channel:  920 ms
//   atomic:    65 ms
```

핵심: 카운터엔 atomic이 최고, Mutex가 다음, 채널은 최악. 채널은 *값을 전달*하는 용도지 *상태 보호*가 아니다.

### 실험 3: RWMutex의 단점

```go
// 읽기 90%, 쓰기 10%, 임계 구역 100ns
//   Mutex:    8M ops/s
//   RWMutex: 12M ops/s   (읽기 비율이 충분히 높아 이득)
// 읽기 99%, 쓰기 1%, 임계 구역 10ns (매우 짧음)
//   Mutex:   50M ops/s
//   RWMutex: 30M ops/s   (RWMutex 오버헤드가 락 시간보다 큼)
// 16개 G가 RLock 동시 진입 시 readerCount CAS 경합 발생
```

### 실험 4: 데드락 시연

```go
var a, b sync.Mutex
func() {
    go func() { a.Lock(); time.Sleep(time.Millisecond); b.Lock() }()
    go func() { b.Lock(); time.Sleep(time.Millisecond); a.Lock() }()
}()
// 락 순서가 일관되지 않으면 데드락 — 런타임이 detect: "all goroutines are asleep"
```

해결: *모든 락을 *전역 순서*로 잡기. context.Lock → user.Lock 같은 규약.

---

## 📊 측정

| 작업 | 시간/op |
|------|--------|
| `atomic.AddInt64` | ~3 ns |
| `Mutex.Lock+Unlock` (무경합) | ~25 ns |
| `Mutex.Lock+Unlock` (16 G 경합) | ~250 ns |
| `RWMutex.RLock+RUnlock` (무경합) | ~30 ns |
| `RWMutex.RLock+RUnlock` (16 G 경합) | ~80 ns |
| `RWMutex.Lock+Unlock` | ~40 ns |
| 채널 ping-pong (버퍼 1) | ~150 ns |
| `WaitGroup.Add/Done` | ~20 ns |
| `Once.Do` (이미 완료) | ~1 ns (atomic load) |
| `sync.Pool.Get+Put` | ~30 ns |
| `sync.Map.Load` (있는 키) | ~10 ns |

핵심:
- atomic > Mutex > RWMutex > 채널 (단순 카운터 기준).
- Mutex는 *무경합 시 매우 빠름*. 경합이 비용을 결정.
- Pool과 atomic.Value 같은 lock-free 추상으로 mutex 경합을 회피할 수 있는지 검토.

---

## 🤔 트레이드오프

| 언어/모델 | 동기화 추상 | Go와의 비교 |
|----------|-----------|------------|
| Java | `synchronized` (모니터), `ReentrantLock`, `j.u.c` | reentrant 기본. JIT가 락 제거(escape analysis) 적극적. |
| C++ | `std::mutex`, `std::shared_mutex`, atomics | OS 의존성 크고, RAII로 자동 해제. Go의 `defer Unlock`이 비슷. |
| Rust | `Mutex<T>`, `RwLock<T>`, `Arc` | **타입이 데이터를 감싸 컴파일러가 보호 강제**. Go보다 안전. |
| Erlang | 락 *없음* (메시지만) | 액터 모델. 공유 상태 자체가 없다. |
| Kotlin | `Mutex` (suspending), `synchronized` | 코루틴 친화적 Mutex. Go와 비슷한 의미. |

**Go의 위치**: 채널을 *권장*하지만 sync 패키지를 *완전히* 제공. 정통 CSP(Erlang)나 정통 락(Java)이 아닌 *혼합 실용주의*. 단점: 어느 도구를 언제 써야 하는지 *개발자 판단*에 맡김. Rust의 타입 시스템처럼 강제하지 않아서 *race를 컴파일 타임에 못 잡는다*. 그래서 `-race` 옵션이 필수 도구.

---

## 📌 핵심 정리

- `sync.Mutex`는 *user-space 상태 머신* — fast path는 CAS 한 번. 경합 시만 OS 세마포어.
- Go 1.9 이후 *기아 방지 모드*: 1ms 넘게 대기한 G가 있으면 unlock 시 직접 핸드오프.
- `RWMutex`는 *읽기가 압도적으로 많고 임계 구역이 길 때*만 이득. 짧은 구역엔 오버헤드.
- `WaitGroup`은 64비트 state 하나로 카운터 + waiter 수 관리. `Add`는 반드시 *고루틴 시작 전*.
- `Once.Do`는 이중 검사 락 + atomic. panic 해도 *시도한 것으로 처리*.
- 카운터는 atomic, 풀은 sync.Pool, 동시 맵은 sync.Map — 각 용도에 맞는 도구.
- **"Share by communicating" 슬로건은 *데이터 흐름*에 대한 조언이지 *상태 보호*에 대한 명령이 아니다.**

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 race가 있는가? 있다면 어떻게 고치는가?

```go
type Cache struct {
    mu sync.Mutex
    m  map[string]int
}
func (c *Cache) Get(k string) int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.m[k]
}
func (c *Cache) GetUnsafe(k string) int {
    return c.m[k]    // ★ 락 없이 읽음
}
```

💡 *해설*: race 있음. 다른 G가 `Get`에서 `m`을 갱신할 수도 있고, 맵은 동시 읽기/쓰기에 안전하지 않다. 심지어 *동시 읽기 두 개*도 hash table resize 중이면 안전 보장 안 됨. 고치는 법: (1) `GetUnsafe` 제거하고 다 Lock 사용, (2) `RWMutex`로 바꾸고 RLock 사용, (3) `sync.Map` 사용 — 단 이는 *추가 vs 삭제가 균형 잡힌 패턴*엔 부적합. (4) 읽기 위주면 `atomic.Pointer[map[string]int]` + copy-on-write.

**Q2.** Mutex의 *기아 방지 모드*는 왜 *기본*이 아니라 *예외 모드*인가? 항상 기아 방지면 공정해서 좋지 않은가?

💡 *해설*: 공정성에는 *처리량 대가*가 있다. Normal 모드는 새로 도착한 G가 락을 채갈 수 있어 *캐시 친화적*(같은 코어에서 락 작업 계속). 기아 모드는 unlock 시 *대기 큐의 G에 직접 핸드오프* — 새 G를 깨우려고 컨텍스트 스위치, 다른 코어로 락 데이터 이동. 처리량 하락이 30%까지. 그래서 Go는 *대부분 normal로 빠르게 처리*, 1ms 넘게 굶은 G가 생기면 *그때만* 공정 모드로 전환. 두 세계의 최선.

**Q3.** `sync.Map`은 표준 `map + Mutex`보다 항상 빠른가? 언제 느린가?

💡 *해설*: 그렇지 않다. `sync.Map`은 *두 가지 시나리오에 특화* — (a) 키 집합이 *대체로 안정적*이고 읽기 위주, (b) 서로 다른 키를 다른 고루틴이 동시 갱신. 일반 워크로드(쓰기 빈번, 키 자주 추가/삭제)에선 *Mutex+map보다 느리다*. 내부 구조: read-only atomic.Pointer가 캐시처럼 동작하고, dirty map은 락으로 보호. 키가 read에 없으면 매번 fallback → 락. 그래서 추가/삭제가 잦으면 read miss가 누적되어 느려진다. 기본은 *Mutex + map*, 특정 패턴이 명확할 때만 sync.Map.

---

<div align="center">

**[⬅️ 이전: context와 취소](./05-context-and-cancellation.md)** | **[홈으로 🏠](../README.md)**

</div>
