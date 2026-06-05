# sync.Pool — P별 로컬 풀과 GC 친화적 객체 재사용

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `sync.Pool`은 *무엇을 위해* 존재하는가? 그냥 객체 캐시와 무엇이 다른가?
- 왜 `Pool`은 *GC 사이클마다* 비워지는가? 영구 풀이 아니라면 어떻게 효과가 있는가?
- "P별 로컬 풀"이 어떻게 *락 없이* 동시 접근을 처리하는가? `poolLocal`/`poolLocalInternal`의 구조는?
- `Pool.Get`이 *누구의 풀*에서 가져오고, 실패하면 어디로 넘어가는가? steal은 어떻게 일어나는가?
- `Pool`을 잘못 쓰면 어떻게 *오히려 메모리 누수*가 되는가? `Put` 전 초기화는 왜 필수인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 짧은 수명 객체의 *할당 폭격*

다음 코드는 HTTP 서버에서 흔하다.

```go
func handler(w http.ResponseWriter, r *http.Request) {
    buf := make([]byte, 4096) // ← 요청마다 4KB 할당
    n, _ := r.Body.Read(buf)
    process(buf[:n])
}
```

요청 10만 RPS면 1초에 10만 번 4KB 할당 → *400MB/s 할당량* → GC가 미친듯이 돌아감 → CPU의 5~20%가 GC + STW 마크 시작/종료에서 지연.

해결책은 *재사용*이다. 풀에서 꺼내 쓰고 다시 풀에 반납한다.

```go
var bufPool = sync.Pool{
    New: func() any { return make([]byte, 4096) },
}

func handler(w http.ResponseWriter, r *http.Request) {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf)
    n, _ := r.Body.Read(buf)
    process(buf[:n])
}
```

하지만 단순 캐시(`chan []byte` 같은)로 만들면 *락 경합*이 GOMAXPROCS=32에서 새 병목이 된다. `sync.Pool`은 *P별 로컬 풀 + GC 협력 + 락프리 fast path*로 이 문제를 해결한다.

### `Pool`은 *영구 캐시가 아니다*

`sync.Pool`의 가장 자주 오해되는 특성: **GC 사이클이 끝나면 풀의 객체들이 회수된다.** 즉, "메모리 압박이 없을 때 살아 있다가, GC가 일어나면 풀이 비어지고, 다음 `Get`은 `New`를 호출하게 된다." 이게 *왜 sync.Pool은 단기 재사용에만 적합*한지의 이유다.

---

## 😱 잘못된 이해

### Before 1: "Pool은 영구 캐시다, 한 번 Put하면 영원히 있다"

```go
// ❌ 잘못된 이해
var bigPool = sync.Pool{
    New: func() any { return loadBigStaticConfig() }, // 100ms 걸림
}
cfg := bigPool.Get().(*Config)
// "이걸로 매번 Get하면 빠르겠지"

// ✅ 실제:
// GC가 두 번 돌면(약 수 분 후) 풀이 비고, 다음 Get에서 New()가 다시 호출.
// 100ms 정지가 갑자기 다시 나타남.
// 영구 캐시는 직접 만들거나 sync.Once / atomic 패턴을 써야 함.
```

### Before 2: "Put 전에 초기화 안 해도 된다"

```go
// ❌ 잘못된 이해
buf := bufPool.Get().([]byte)
// 이전 사용자가 쓴 데이터가 그대로 있음!
copy(buf, secretData)
bufPool.Put(buf) // ← 다음 Get하는 사람이 secretData를 봄

// ✅ 실제:
// 풀에서 꺼낸 객체는 *이전 상태*가 남아있다.
// 사용 전 reset(buf = buf[:0]), 사용 후 민감 정보 zeroize 필요.
```

### Before 3: "Pool에 큰 객체 넣으면 메모리 절약"

```go
// ❌ 잘못된 이해
var hugePool = sync.Pool{
    New: func() any { return make([]byte, 10<<20) }, // 10MB
}
// "10MB 객체를 풀에 넣으면 재할당 안 하니까 좋아"

// ✅ 실제:
// 큰 객체일수록 풀이 GC 사이클 사이 *살아있는 동안* 메모리 점유.
// 또한 풀의 객체가 큰 객체를 *참조*하면 GC가 그 객체도 못 회수.
// 풀 객체는 작고 균일한 게 이상적. 크기 가변이면 너무 큰 건 Put 거부.
```

---

## ✨ 올바른 이해와 패턴

### 좋은 쓰임

- **bufio.Reader/Writer** (Go 표준 라이브러리 내부)
- **HTTP 응답 핸들러의 `[]byte` 버퍼**
- **JSON 인코더/디코더의 임시 버퍼**
- **fmt 패키지의 `ppFree` 풀** (Println 등)

### 패턴: Reset → Use → Put

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func render(data any) string {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()                  // ← 필수
    defer bufPool.Put(buf)       // ← defer로 누락 방지
    json.NewEncoder(buf).Encode(data)
    return buf.String()
}
```

### 패턴: 큰 버퍼 거부

```go
const maxBufSize = 64 << 10

func putBuf(b *bytes.Buffer) {
    if b.Cap() > maxBufSize {
        return // ← 풀에 넣지 않음, GC가 회수
    }
    b.Reset()
    bufPool.Put(b)
}
```

이건 `fmt` 패키지의 `ppFree.Put`에서도 쓰는 기법이다.

---

## 🔬 내부 동작 원리

### 구조: poolLocal per P

`sync/pool.go`의 핵심 자료구조.

```go
// sync/pool.go (단순화)
type Pool struct {
    noCopy noCopy

    local     unsafe.Pointer // *[P]poolLocal
    localSize uintptr        // size of the local array

    victim     unsafe.Pointer // local from previous cycle
    victimSize uintptr

    New func() any
}

type poolLocalInternal struct {
    private any        // P에서만 접근 (락 없음)
    shared  poolChain  // P가 push/pop, 다른 P는 popTail (steal)
}

type poolLocal struct {
    poolLocalInternal
    // 캐시 라인 padding: false sharing 방지
    pad [128 - unsafe.Sizeof(poolLocalInternal{})%128]byte
}
```

핵심 아이디어:

1. P별 `poolLocal`이 있다. 각 P는 *자기 것에 락 없이 접근*.
2. `private`은 단일 객체 슬롯. P가 *독점*적으로 read/write.
3. `shared`는 양방향 큐(`poolChain`). 자기 P는 head에 push/pop, 다른 P는 tail에서 steal.
4. 캐시 라인 패딩으로 *false sharing* 방지.

### `Get`의 흐름

```go
// sync/pool.go (단순화)
func (p *Pool) Get() any {
    l, pid := p.pin() // 현재 G를 P에 고정, 그 P의 poolLocal 반환
    x := l.private    // 1. private에서 꺼냄 (가장 빠름)
    l.private = nil
    if x == nil {
        x, _ = l.shared.popHead() // 2. 내 shared에서 꺼냄
        if x == nil {
            x = p.getSlow(pid)    // 3. 다른 P에서 steal, victim cache 확인
        }
    }
    runtime_procUnpin()
    if x == nil && p.New != nil {
        x = p.New()               // 4. 새로 만듦
    }
    return x
}

func (p *Pool) getSlow(pid int) any {
    size := runtime_LoadAcquintptr(&p.localSize)
    locals := p.local
    // 다른 모든 P를 돌며 shared의 tail에서 steal
    for i := 0; i < int(size); i++ {
        l := indexLocal(locals, (pid+i+1)%int(size))
        if x, _ := l.shared.popTail(); x != nil {
            return x
        }
    }
    // 그래도 없으면 victim cache 확인 (지난 GC 사이클의 풀)
    size = atomic.LoadUintptr(&p.victimSize)
    if uintptr(pid) >= size { return nil }
    locals = p.victim
    l := indexLocal(locals, pid)
    if x := l.private; x != nil {
        l.private = nil
        return x
    }
    // victim의 shared도 시도
    for i := 0; i < int(size); i++ {
        l := indexLocal(locals, (pid+i)%int(size))
        if x, _ := l.shared.popTail(); x != nil {
            return x
        }
    }
    atomic.StoreUintptr(&p.victimSize, 0)
    return nil
}
```

### `Put`의 흐름

```go
func (p *Pool) Put(x any) {
    if x == nil { return }
    l, _ := p.pin()
    if l.private == nil {
        l.private = x    // 가장 빠름
    } else {
        l.shared.pushHead(x) // private 차있으면 shared로
    }
    runtime_procUnpin()
}
```

### GC와의 협력: `poolCleanup`

```go
// runtime/mgc.go가 GC 시작 시 호출
func poolCleanup() {
    for _, p := range allPools {
        // victim ← local, local 비움
        p.victim = p.local
        p.victimSize = p.localSize
        p.local = nil
        p.localSize = 0
    }
}
```

이 *두 단계* 메커니즘이 핵심이다.

- GC 1회차: `local`이 `victim`으로 강등됨. 객체들은 아직 살아있음.
- GC 2회차: `victim`도 비워짐. 이제 진짜 회수.

즉, 풀의 객체는 *최대 2 GC 사이클* 동안 살아남는다. "사용량이 안정적이면 GC 사이에 재사용 발생, 사용량이 0이면 두 사이클 후 회수"라는 균형이 이렇게 만들어진다.

### `pin`: 왜 락 없이 안전한가

```go
// sync/pool.go
func (p *Pool) pin() (*poolLocal, int) {
    pid := runtime_procPin() // ← 현재 G를 이 P에 고정 (선점 막음)
    // ... local[pid]를 반환
}
```

`runtime_procPin`은 *현재 M의 G가 다른 P로 이동하지 못하게* 잠근다. 그동안 그 P의 `poolLocal`을 *독점적으로* 접근할 수 있다. `unpin`까지의 코드는 *짧은 락프리 임계 구간*이 된다. 이게 GOMAXPROCS=32에서도 락 경합이 없는 비결이다.

---

## 💻 실험으로 확인하기

### 실험 1: 할당 감소 측정

```go
// pool_bench_test.go
package main

import (
    "bytes"
    "sync"
    "testing"
)

var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func BenchmarkNoPool(b *testing.B) {
    for i := 0; i < b.N; i++ {
        buf := new(bytes.Buffer)
        buf.WriteString("hello world hello world")
        _ = buf.String()
    }
}

func BenchmarkWithPool(b *testing.B) {
    for i := 0; i < b.N; i++ {
        buf := bufPool.Get().(*bytes.Buffer)
        buf.Reset()
        buf.WriteString("hello world hello world")
        _ = buf.String()
        bufPool.Put(buf)
    }
}
```

```bash
go test -bench=. -benchmem
# BenchmarkNoPool-8     20000000   60 ns/op   64 B/op  2 allocs/op
# BenchmarkWithPool-8   50000000   24 ns/op    0 B/op  0 allocs/op
```

할당 2회 → 0회, 2.5배 빨라짐. 더 중요한 건 GC 압박 감소다.

### 실험 2: GC 사이클 후 풀이 비는지 확인

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    p := sync.Pool{New: func() any { return new([1024]byte) }}

    // 풀에 100개 넣음
    var bufs []*[1024]byte
    for i := 0; i < 100; i++ {
        bufs = append(bufs, p.Get().(*[1024]byte))
    }
    for _, b := range bufs {
        p.Put(b)
    }

    fmt.Println("before GC: Get returns existing")
    x := p.Get()
    fmt.Printf("x=%p\n", x)
    p.Put(x)

    runtime.GC() // 1차 GC: local → victim
    runtime.GC() // 2차 GC: victim 비워짐

    fmt.Println("after 2 GC: pool is empty")
    y := p.Get() // ← New() 호출됨
    fmt.Printf("y=%p (likely new allocation)\n", y)
}
```

### 실험 3: P별 로컬 풀 동시성

```bash
GOMAXPROCS=8 go test -bench=BenchmarkWithPool -cpu=1,2,4,8
# BenchmarkWithPool      50000000   24 ns/op
# BenchmarkWithPool-2    50000000   13 ns/op
# BenchmarkWithPool-4    50000000    7 ns/op
# BenchmarkWithPool-8    50000000    4 ns/op
```

거의 *선형 스케일*. 락 기반 풀이라면 코어 수가 늘수록 오히려 느려진다.

---

## 📊 측정

### Pool 사용 효과 (실제 HTTP 서버)

```text
시나리오: JSON 응답 1KB, 100k RPS, 8 코어

                  | alloc/req | GC freq | p99 lat | CPU GC%
------------------|-----------|---------|---------|--------
no pool           | 8.2 KB    | 11 Hz   | 14ms    | 18%
sync.Pool         | 1.4 KB    | 2.5 Hz  | 6ms     | 4%
channel pool(N=8) | 1.5 KB    | 2.7 Hz  | 9ms     | 5%
```

채널 풀은 거의 비슷한 할당 감소를 보이지만 *지연 변동*이 크다 (락 경합).

### 메모리 압박 시 거동

```text
풀에 객체 1000개 유지, RSS 60MB
→ GC 1회: 풀은 그대로, RSS 60MB
→ GC 2회 (사용량 0): 풀 비워짐, RSS 25MB로 하락
→ 다시 트래픽 시작: 첫 1000개는 New() 호출 (cold start), 이후 안정
```

이 *cold start spike*가 sync.Pool의 가장 큰 운영 함정이다. 트래픽 변동이 큰 서비스에서는 지연 spike로 나타난다.

---

## 🤔 트레이드오프

### vs `chan T` 기반 풀

- **channel pool**: 명시적 크기 제한 가능, FIFO. 그러나 *락 경합*과 *블로킹*.
- **sync.Pool**: 락프리 fast path, P별 분산. GC 협력으로 자동 크기 조절.
- 결론: 객체 재사용은 거의 항상 `sync.Pool`이 우월. 채널은 *연결 풀*처럼 수명/리소스 관리가 필요한 경우만.

### vs Java의 객체 풀 (Apache Commons Pool 등)

- **Java**: 명시적 size/min/max, eviction 정책 풍부. 그러나 동기화 비용 큼.
- **Go**: 단순하지만 GC와 협력으로 자동 관리. 세밀한 제어는 없음.

### vs Rust의 `Vec::with_capacity` 재사용

- **Rust**: `Vec`을 `clear()`하고 재사용. 소유권 시스템이 강제하므로 *공유 풀*은 `Mutex`나 `crossbeam` 등 필요.
- **Go**: 런타임 도움으로 *공유 풀이 락프리*. 대신 컴파일 타임 안전성은 양보.

### vs Node.js / V8

- V8은 *세대별 GC* + 스레드-로컬 할당 버퍼(TLAB)로 짧은 객체 할당이 *이미 매우 싸다*. 사용자가 명시적 풀을 거의 안 만듦.
- Go도 TCMalloc 기반 mcache로 작은 객체는 빠르지만, *GC 압박* 자체가 비싸기 때문에 풀이 효과.

---

## 📌 핵심 정리

1. **`sync.Pool`은 단기 재사용용**: GC 사이클마다 비워진다. 영구 캐시 아님.
2. **P별 로컬 풀 + victim cache**: 락프리 fast path, 두 단계 회수로 사용량 변동 흡수.
3. **`Get` 순서**: private → shared.head → 다른 P의 shared.tail (steal) → victim → `New()`.
4. **`Put` 전 reset, 큰 객체는 거부**: 풀의 객체는 *작고 균일*해야 효과적.
5. **`procPin`이 락프리의 핵심**: G가 P를 떠나지 못하게 잠그는 동안 임계 구간 실행.
6. **콜드 스타트 주의**: 트래픽 변동 + GC 회수가 겹치면 지연 spike. 모니터링 필요.

---

## 🤔 생각해볼 문제

### Q1
`sync.Pool`에 넣은 `*bytes.Buffer`가 내부적으로 100MB 슬라이스를 참조하고 있다. 풀에 100개를 Put한 뒤 트래픽이 멈췄다. 메모리는 언제 회수되는가? GC pacer는 이 메모리를 어떻게 인식하는가?

💡 **해설**

- 풀에 들어간 객체는 `local`/`victim`을 통해 *루트에서 도달 가능*. 따라서 GC는 회수하지 않음.
- GC 1회 후: `local → victim`. 객체들 여전히 살아있음.
- GC 2회 후: `victim` 비워짐. 이제 객체들에 대한 *루트 참조 없음*. 다음 마크 단계에서 회수.
- GC pacer는 *살아있는 힙 크기*를 기준으로 다음 GC 타이밍을 정함. 풀의 객체가 라이브 힙에 포함되므로, `GOGC=100`이면 *풀 크기의 2배*가 될 때 다음 GC 트리거.
- 결론: 트래픽 멈춤 후 *2번의 GC 사이클* 후에 회수. 보통 수 초~수십 초. 큰 객체를 풀에 두면 *GC가 멀어져* 회수 지연.

### Q2
GOMAXPROCS=1일 때 `sync.Pool`은 *어떤 장점도 없는가*? 단순 슬라이스 캐시와 같은가?

💡 **해설**

- 락프리 이점은 사라짐 (락 경합이 애초에 없음). 하지만:
- 여전히 `New` 호출 회수 감소 → 할당/GC 압박 감소.
- GC 협력으로 *자동 크기 조절* (사용량 적을 때 회수).
- 사용자가 만든 슬라이스 캐시는 *영구* — 풀의 자동 회수가 메모리 절약에 도움.
- 따라서 GOMAXPROCS=1에서도 sync.Pool이 *알맞은 선택*이지만, 단일 객체라면 `sync.Once` + 변수가 더 단순.

### Q3
`Pool.New`를 nil로 두면 어떻게 되는가? `Get`은 무엇을 반환하는가? 이게 어떤 패턴에 쓸모 있는가?

💡 **해설**

- `New=nil`이고 풀이 비어있으면 `Get`은 `nil` 반환.
- 패턴: *재사용은 하되, 새로 만드는 비용이 풀에 넣을 가치가 없거나, 호출자가 다른 fallback을 가진 경우*.
- 예: 큰 객체의 *우연한 재사용*. `nil`이면 호출자가 다른 경로로 가도록 함.
- `bufio.NewReaderSize`가 내부적으로 `bufio.Reader`의 `Reset`을 호출하는 패턴에서, 풀에 있으면 재사용, 없으면 새 객체를 *호출자 컨텍스트에 맞게* 만드는 식.

---

<div align="center">

**[⬅️ 이전: net/http 서버 내부](./01-net-http-server.md)** | **[다음: time과 타이머 ➡️](./03-time-and-timers.md)**

</div>
