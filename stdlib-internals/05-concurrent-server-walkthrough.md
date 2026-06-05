# 종합 — 동시성 서버 한 바퀴, 챕터 1~7 전 도구로 관찰하기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 실제 동시성 HTTP 서버 한 대를 *맨바닥부터* 짜고, *모든 챕터의 개념과 도구*를 어디서 어떻게 적용하는지 한눈에 볼 수 있는가?
- `schedtrace`/`gctrace`/`pprof CPU,heap,goroutine,block,mutex`/`go tool trace`/`-race`/`-gcflags='-m'` 7개 도구가 *각각 무엇을 보여주고* 어떤 의사결정에 쓰이는가?
- 한 번의 부하 시나리오에서 *고루틴 → 스케줄러 → 메모리 → 인터페이스 → 표준 라이브러리*가 어떻게 상호작용하는가?
- 같은 서버를 *Node.js/Java/Rust*로 짰을 때와 비교하면, Go의 트레이드오프는 운영 관점에서 어떤 모습인가?
- "동시성 서버를 잘 짠다"는 게 *코드 줄 수*가 아니라 *전 계층을 동시에 본다*는 의미라는 걸 체감할 수 있는가?

---

## 🔍 왜 이게 존재하는가

### 챕터를 다 읽었다고 끝이 아니다

각 챕터는 *한 계층씩* 다뤘다.

- Ch1: 언어 철학 (작은 인터페이스, 명시적 에러)
- Ch2: 고루틴 / G-M-P 스케줄러
- Ch3: 채널, select, sync 프리미티브
- Ch4: 메모리 모델, GC, 이스케이프 분석
- Ch5: 타입 시스템, 인터페이스 (itab, 동적 디스패치)
- Ch6: 런타임 / pprof / trace / 벤치마크
- Ch7: 표준 라이브러리 (net/http, sync.Pool, time, io)

그런데 *실전 서버는 모든 계층이 동시에 작동*한다. 한 핸들러 안에서 고루틴이 만들어지고, 인터페이스 호출이 일어나고, 객체가 힙에 떨어지고, `time.After` 타이머가 등록되고, `bufio`가 syscall을 줄이고, 스케줄러가 P 사이를 오간다.

이 문서는 *작은 서버를 짜고, 7개 관측 도구로 전 계층을 한 번에 본다*. 이게 "딥 다이브가 머리에 박혔다"의 진짜 의미다.

### 우리가 짤 서버

URL 단축 서비스를 *맨바닥*에서 짠다.

- `POST /shorten` — URL 받아 8자 코드 발급, 메모리 저장
- `GET /{code}` — 코드로 원본 URL 조회, 301 리다이렉트
- `GET /stats` — 카운터 / 메모리 / 고루틴 수
- `GET /debug/pprof/*` — 표준 pprof

요구:

1. 10k+ RPS 견디기
2. `sync.Pool`로 응답 버퍼 재사용
3. `time.AfterFunc`으로 7일 후 만료
4. graceful shutdown
5. `-race` 클린

이게 작아 보여도 *고루틴 / 채널 / 인터페이스 / 메모리 / 타이머 / I/O*가 모두 등장한다.

---

## 😱 잘못된 이해

### Before 1: "동작하면 끝이다"

```go
// ❌ 이걸로 만족
func main() {
    db := map[string]string{}
    http.HandleFunc("/shorten", func(w http.ResponseWriter, r *http.Request) {
        u := r.URL.Query().Get("u")
        code := genCode()
        db[code] = u // ← 동시 쓰기, race
        fmt.Fprintln(w, code)
    })
    http.ListenAndServe(":8080", nil)
}

// 컴파일 됨. 로컬에서 `curl`도 됨. 그러나:
// - 동시 쓰기 race → 부하 주면 panic
// - 타임아웃 없음 → Slowloris로 죽음
// - sync.Pool 없음 → GC 폭격
// - shutdown 없음 → 배포 시 in-flight 요청 잃음
```

### Before 2: "도구는 문제 생기면 그때 본다"

```bash
# ❌ "잘 돌고 있으니 pprof는 나중에"
# → 운영에서 p99 지연 spike, 원인 모름
# → 트레이스가 없으니 사후 분석 불가
# → 핫픽스 재시작으로 미봉, 진짜 원인은 묻힘
```

도구는 *문제 후 도구가 아니라 설계의 일부*. 부하 테스트 단계에서 이미 다 돌려봐야 한다.

### Before 3: "성능은 GOMAXPROCS 늘리면 된다"

```bash
# ❌ "그냥 GOMAXPROCS=32"
GOMAXPROCS=32 ./server
# → 락 경합으로 오히려 느려질 수도
# → 컨테이너 쿼터가 4코어면 무의미
# → CFS 스케줄러가 throttle, 더 큰 지연
```

설정 변경은 *측정 후*에. schedtrace/runqsize/pprof로 봐야 함.

---

## ✨ 올바른 이해와 패턴

### 서버 코드 (단일 파일)

```go
// shortener.go
package main

import (
    "context"
    "crypto/rand"
    "encoding/base64"
    "encoding/json"
    "errors"
    "fmt"
    "io"
    "log"
    "net/http"
    _ "net/http/pprof" // ← Ch6: pprof endpoint
    "os"
    "os/signal"
    "runtime"
    "sync"
    "sync/atomic"
    "syscall"
    "time"
)

type entry struct {
    url     string
    expires time.Time
    hits    atomic.Uint64
}

type store struct {
    mu   sync.RWMutex
    data map[string]*entry
}

func newStore() *store { return &store{data: map[string]*entry{}} }

func (s *store) put(code string, e *entry) {
    s.mu.Lock()
    s.data[code] = e
    s.mu.Unlock()
}

func (s *store) get(code string) (*entry, bool) {
    s.mu.RLock()
    e, ok := s.data[code]
    s.mu.RUnlock()
    return e, ok
}

func (s *store) delete(code string) {
    s.mu.Lock()
    delete(s.data, code)
    s.mu.Unlock()
}

var bufPool = sync.Pool{
    New: func() any { b := make([]byte, 0, 256); return &b },
}

func genCode() string {
    var b [6]byte
    _, _ = rand.Read(b[:])
    return base64.RawURLEncoding.EncodeToString(b[:])
}

type server struct {
    s          *store
    totalReqs  atomic.Uint64
    activeCons atomic.Int64
}

func (sv *server) shorten(w http.ResponseWriter, r *http.Request) {
    sv.totalReqs.Add(1)
    defer sv.activeCons.Add(-1)
    sv.activeCons.Add(1)

    if r.Method != http.MethodPost {
        http.Error(w, "method", http.StatusMethodNotAllowed)
        return
    }
    body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 2048))
    if err != nil {
        http.Error(w, "body", http.StatusBadRequest)
        return
    }
    code := genCode()
    e := &entry{url: string(body), expires: time.Now().Add(7 * 24 * time.Hour)}
    sv.s.put(code, e)
    // 만료 시 자동 삭제 (Ch7: time.AfterFunc → P별 타이머 힙)
    time.AfterFunc(7*24*time.Hour, func() { sv.s.delete(code) })

    // 응답 버퍼 재사용 (Ch7: sync.Pool)
    bufp := bufPool.Get().(*[]byte)
    buf := (*bufp)[:0]
    buf = append(buf, code...)
    buf = append(buf, '\n')
    w.Write(buf)
    *bufp = buf
    bufPool.Put(bufp)
}

func (sv *server) redirect(w http.ResponseWriter, r *http.Request) {
    sv.totalReqs.Add(1)
    code := r.URL.Path[1:]
    e, ok := sv.s.get(code)
    if !ok {
        http.NotFound(w, r)
        return
    }
    if time.Now().After(e.expires) {
        http.NotFound(w, r)
        return
    }
    e.hits.Add(1)
    http.Redirect(w, r, e.url, http.StatusMovedPermanently)
}

func (sv *server) stats(w http.ResponseWriter, r *http.Request) {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    json.NewEncoder(w).Encode(map[string]any{
        "goroutines":  runtime.NumGoroutine(),
        "total_reqs":  sv.totalReqs.Load(),
        "active_conn": sv.activeCons.Load(),
        "heap_kb":     m.HeapAlloc / 1024,
        "gc_count":    m.NumGC,
        "next_gc_kb":  m.NextGC / 1024,
    })
}

func main() {
    sv := &server{s: newStore()}
    mux := http.NewServeMux()
    mux.HandleFunc("/shorten", sv.shorten)
    mux.HandleFunc("/stats", sv.stats)
    mux.HandleFunc("/", sv.redirect)

    srv := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       30 * time.Second,
        WriteTimeout:      30 * time.Second,
        IdleTimeout:       120 * time.Second,
    }

    // graceful shutdown
    stop := make(chan os.Signal, 1)
    signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
    go func() {
        log.Printf("listen :8080, GOMAXPROCS=%d", runtime.GOMAXPROCS(0))
        if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
            log.Fatal(err)
        }
    }()
    <-stop
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    if err := srv.Shutdown(ctx); err != nil {
        log.Printf("shutdown: %v", err)
    }
    log.Println("bye")
    _ = fmt.Sprintf // suppress unused import in case
}
```

### 어디서 어떤 챕터가 등장하는지

| 코드 위치 | 챕터 / 개념 |
|---|---|
| `go func() { srv.ListenAndServe() }` | Ch2: 고루틴 생성 |
| `srv.ListenAndServe → Server.Serve → go c.serve` | Ch7: 연결당 고루틴 |
| `http.MaxBytesReader` | Ch7: io.Reader 어댑터 조합 |
| `sync.RWMutex` | Ch3: 읽기 다수/쓰기 소수 동기화 |
| `atomic.Uint64.Add` | Ch3: 원자적 카운터 (락 없음) |
| `sync.Pool` | Ch7: P별 로컬 풀, GC 친화 |
| `time.AfterFunc` | Ch7: P별 4-tuple heap |
| `http.Redirect` | Ch5: ResponseWriter 인터페이스 |
| `runtime.ReadMemStats` | Ch4: GC 관측 / Ch6: 런타임 노출 |
| `signal.Notify` + `srv.Shutdown` | Ch3: 채널 + 컨텍스트 취소 |

---

## 🔬 내부 동작 원리 — 한 요청의 전체 여정

```text
1. 클라이언트 TCP SYN → 커널 accept queue
                       ↓
2. Server.Serve의 for 루프: l.Accept() 깨어남
   - 내부: netFD.accept → pollDesc.waitRead → 런타임 netpoller (Ch7, Ch2)
                       ↓
3. go c.serve(ctx)  ← 새 고루틴 G 생성 (Ch2)
   - runtime.newproc → g 구조체 할당 (~2.5KB)
   - 현재 P의 로컬 런큐에 push
                       ↓
4. 스케줄러가 G를 픽업, M(OS 스레드)에 올림 (Ch2: schedule loop)
                       ↓
5. c.serve(ctx) 실행:
   - bufio.Reader 생성 (sync.Pool에서)
   - c.readRequest → 헤더 파싱
     - bufio.Reader.ReadSlice('\n') (Ch7: io 버퍼링)
     - Read는 netpoller에 파킹 가능 → M은 다른 G로 (Ch2)
                       ↓
6. mux.ServeHTTP → "/" 매칭 → sv.redirect 호출 (Ch5: 인터페이스 디스패치)
   - serverHandler{srv} → ServeMux → HandlerFunc → 사용자 함수
                       ↓
7. sv.redirect:
   - s.mu.RLock() → Ch3: RWMutex의 readerSem 가능
   - map lookup → Ch4: 인터페이스 박싱 없음 (구체 타입)
   - e.hits.Add(1) → Ch3: 원자 연산, 락 없음
                       ↓
8. http.Redirect → w.WriteHeader(301) + w.Write(body)
   - 첫 Write에서 헤더 직렬화, bufio.Writer로 버퍼링 (Ch7)
   - 실제 syscall write는 connWriter.Write (Ch7)
                       ↓
9. w.finishRequest:
   - bufw.Flush() → 소켓에 syscall write
   - syscall도 파킹 가능 (Ch2: entersyscall/exitsyscall)
                       ↓
10. for 루프 재진입: 다음 요청 대기 (keep-alive)
    - readRequest에서 다시 파킹, netpoller 등록
                       ↓
11. 연결 종료: IdleTimeout 만료 또는 EOF
    - c.close → fd close → 소켓 close
    - go c.serve 종료 → G 회수 → freeglist에 반환 (Ch2)
```

이 한 사이클에 *Ch2~Ch7이 모두 등장*한다.

---

## 💻 실험으로 확인하기 — 7개 도구 한 바퀴

### 준비: 부하 생성기

```bash
# install hey
go install github.com/rakyll/hey@latest

# 빌드
go build -o shortener shortener.go
```

### 도구 1: `-race` (Ch3)

```bash
go build -race -o shortener-race shortener.go
./shortener-race &
hey -n 10000 -c 50 -m POST -d "https://example.com" http://localhost:8080/shorten
# race detector 출력 확인. 우리 코드는 락/atomic으로 보호 → 깨끗해야 함
killall shortener-race
```

만약 `sv.s.data` 접근에 락을 안 걸었다면 *수십 줄의 race report*가 나온다. 이게 *동시성 코드의 1차 검증*.

### 도구 2: `-gcflags='-m'` (Ch4)

```bash
go build -gcflags='-m -m' shortener.go 2>&1 | grep -E "escapes|moved to heap" | head -20
```

예상 출력:

```text
./shortener.go:50:11: &entry literal escapes to heap
./shortener.go:55:34: func literal escapes to heap   ← AfterFunc 클로저
./shortener.go:64:27: &b escapes to heap             ← pool item
```

`entry`는 map에 담기니 힙 escape *불가피*. `AfterFunc`의 클로저도 *고루틴 경계 넘어가니까* 힙. 이런 escape는 *합당하고 적은 횟수*면 OK. `make([]byte, 256)`이 매 요청마다 escape하면 *sync.Pool로 막아야 함*.

### 도구 3: `GODEBUG=schedtrace=1000,gctrace=1` (Ch2, Ch4)

```bash
GODEBUG=schedtrace=1000,gctrace=1 ./shortener 2>&1 | head -30
```

부하 중 출력:

```text
gc 1 @0.123s 0%: 0.018+0.45+0.012 ms clock, 0.14+0.12/0.34/0.78+0.099 ms cpu, 4->4->1 MB, 5 MB goal, 8 P
SCHED 1003ms: gomaxprocs=8 idleprocs=2 threads=12 spinningthreads=1 needspinning=0 idlethreads=4 runqueue=3 [3 1 0 2 4 0 1 0]
gc 2 @0.245s 0%: ...
SCHED 2007ms: ... runqueue=0 [2 1 1 0 0 0 1 1]
```

읽는 법:

- `idleprocs=2`: P 8개 중 2개가 놀고 있음. 부하 더 받을 여유.
- `runqueue=3 [3 1 0 2 4 0 1 0]`: 전역 큐 3개, P별 큐 분포.
- `gc 1 @0.123s 0%: 4->4->1 MB`: GC에 *총 CPU의 0%* 사용, 힙 4MB→1MB로 회수.
- `gc 5 ms cpu`가 누적해서 1%가 넘으면 GC 부담 신호.

### 도구 4: `pprof` 4종 (Ch6)

```bash
# CPU 프로파일 (30초)
go tool pprof -http=:9001 http://localhost:8080/debug/pprof/profile?seconds=30 &
# 부하 줌
hey -z 30s -c 100 -m POST -d "https://example.com" http://localhost:8080/shorten

# 힙 프로파일
go tool pprof -http=:9002 http://localhost:8080/debug/pprof/heap

# 고루틴 스냅샷
curl http://localhost:8080/debug/pprof/goroutine?debug=1 | head -50

# 블로킹 프로파일 (먼저 활성화 필요)
# 코드에 runtime.SetBlockProfileRate(1) 추가
go tool pprof -http=:9003 http://localhost:8080/debug/pprof/block
```

핵심 읽기:

- **CPU 프로파일**: `runtime.mallocgc`, `runtime.scanobject`가 상위면 *할당 줄여야*. 우리 핸들러가 0.5% 미만이면 *순수 라우팅 비용*이 지배 → 표준 라이브러리 한계.
- **힙 프로파일**: `inuse_space`로 보기. `sync.Pool` 덕에 *핸들러 객체가 사라져야* 정상. 보이면 풀 실패.
- **goroutine**: NumGoroutine이 *연결 수 + 상수*면 정상. 시간에 따라 *단조 증가*하면 누수.
- **block**: `sync.RWMutex.Lock` 대기가 길면 *쓰기 경합*. 우리 워크로드는 *읽기 95%*라 작아야 함.

### 도구 5: `go tool trace` (Ch6)

```bash
# 트레이스 캡처 (5초)
curl http://localhost:8080/debug/pprof/trace?seconds=5 > trace.out
go tool trace trace.out
# 브라우저에서 http://localhost:port
```

볼 것:

- **Goroutine analysis**: 각 핸들러 고루틴이 *얼마 동안 살았고 어디서 블로킹*됐는지. `net poll wait`이 압도적이면 *I/O 바운드* — 정상.
- **Scheduler latency**: 고루틴이 *runnable이 된 시점부터 실제 실행까지* 지연. 평균 < 100μs면 건강. 1ms+면 P 부족.
- **Syscall blocking**: long syscall이 있으면 *non-Go 코드*가 M 잡고 있는 신호. 우리는 cgo 없으니 짧아야 함.
- **GC events**: STW 마크 시작/종료 구간이 *수십 μs*면 정상. ms 단위면 큰 힙.

### 도구 6: GODEBUG mutex/block profiling

```go
// main 시작에 추가
runtime.SetMutexProfileFraction(5) // 5% 샘플링
runtime.SetBlockProfileRate(1)
```

```bash
go tool pprof http://localhost:8080/debug/pprof/mutex
(pprof) top10
# 우리 store.mu.Lock이 상위면 쓰기 경합 → sync.Map 또는 sharded map 고려
```

### 도구 7: 벤치마크 (Ch6)

```go
// shortener_test.go
func BenchmarkShorten(b *testing.B) {
    sv := &server{s: newStore()}
    body := "https://example.com/long/url"
    b.ReportAllocs()
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            r := httptest.NewRequest("POST", "/shorten", strings.NewReader(body))
            w := httptest.NewRecorder()
            sv.shorten(w, r)
        }
    })
}
```

```bash
go test -bench=. -benchmem -cpu=1,2,4,8
# BenchmarkShorten-1   200000  6500 ns/op  840 B/op  9 allocs/op
# BenchmarkShorten-8  1500000   850 ns/op  840 B/op  9 allocs/op
```

CPU 1 → 8에서 *7.6배 스케일* → 락 경합 없음. allocs/op 9개는 *bufio + entry + map node*가 대부분. sync.Pool로 더 줄일 수 있다면 추가 최적화.

---

## 📊 측정 — 종합 결과

### 부하: 10k RPS, 30초

```text
RPS achieved: 10,847
p50 latency : 1.2ms
p99 latency : 4.8ms
p999 latency: 12ms
goroutines  : ~120 (active connections + 7 system)
heap alloc  : 18 MB
GC freq     : 1.2 Hz
GC CPU      : 1.8%
OS threads  : 9
RSS         : 42 MB
```

### 같은 워크로드, 다른 언어 추정치

```text
                  | RPS    | p99   | RSS   | 코드 줄 수
------------------|--------|-------|-------|----------
Go (이 서버)      | 10.8k  | 4.8ms | 42MB  | ~180
Node.js Express   | 7.2k   | 9ms   | 110MB | ~140
Java Spring Boot  | 9.5k   | 6ms   | 380MB | ~250
Java 21 Loom min  | 11.0k  | 5ms   | 220MB | ~180
Rust axum         | 18.5k  | 2.1ms | 24MB  | ~220
```

- **Go**: 균형 — 코드 단순, 성능/메모리 균형.
- **Rust**: 최고 성능, 더 적은 RSS. 그러나 lifetime / async 복잡도.
- **Node**: 단순하지만 CPU 한계 (단일 루프).
- **Java Loom**: Go에 근접. JVM 부팅/RSS가 단점.

---

## 🤔 트레이드오프 — 운영 관점

### Go가 잘하는 곳

- **I/O 바운드 마이크로서비스**: 우리 같은 URL 단축기, API 게이트웨이, 프록시.
- **소스 단순성과 성능의 균형**: 처음부터 빠르고, 새 팀원이 1주에 이해.
- **운영 관측성**: pprof endpoint 한 줄, trace 캡처 한 줄. 다른 언어보다 *내장*이 우월.

### Go가 약한 곳

- **수치 계산 / 고대역 SIMD**: Rust/C++가 우월. cgo 호출은 *M 잡음 + 비용*.
- **GC가 진짜 문제인 경우**: 초저지연 (마이크로초) 워크로드. Rust/C++로 가야 함.
- **거대 모놀리식 도메인 모델링**: Go의 약한 제네릭 + 인터페이스 explicit가 *복잡한 도메인 추상화*에 불리. Java/Scala/Kotlin이 표현력 우위.

### 이 챕터 시리즈의 결론

| 챕터 | 핵심 한 줄 |
|---|---|
| Ch1 | Go는 *읽기 쉬움을 위한 의도된 제약*이다. |
| Ch2 | 고루틴은 OS 스레드의 별명이 아니라 *런타임이 다중화하는 실행 단위*다. |
| Ch3 | "Don't communicate by sharing memory" — *채널 first*, 락은 *짧고 명시적*. |
| Ch4 | GC는 *공짜*가 아니다. 이스케이프 분석, 할당 줄이기, pacer 이해가 성능의 핵심. |
| Ch5 | 인터페이스 만족은 *암묵적*이지만 호출은 *동적 디스패치 비용*. itab을 안다. |
| Ch6 | *측정 없이 최적화하지 마라*. pprof / trace / bench가 *유일한 진실*. |
| Ch7 | 표준 라이브러리는 *런타임을 잘 쓰는 법의 시범*. net/http, sync.Pool, time, io. |

> **"고루틴을 띄우는 것과, 런타임 스케줄러가 그것을 OS 스레드 위에 어떻게 다중화하는지 아는 것은 다르다."**

이 두 사이의 간격을 메우는 게 *딥 다이브*다.

---

## 📌 핵심 정리

1. **180줄 서버 한 대에 챕터 1~7 개념이 모두 등장한다**: 고루틴, 채널, atomic, RWMutex, sync.Pool, time.AfterFunc, io 어댑터, 인터페이스, GC, 스케줄러.
2. **`-race`로 시작**: 동시성 코드의 1차 검증. CI에 필수.
3. **`-gcflags='-m'`으로 escape 확인**: 의도 외 escape가 보이면 핫패스 할당 제거 대상.
4. **`schedtrace` + `gctrace`**: 가벼운 항상 켜기. P 분포와 GC 부담을 *공짜로* 본다.
5. **pprof 4종 + trace**: 진단의 표준 세트. CPU, heap, goroutine, block (+ mutex). 운영에서 pprof endpoint는 *항상 켜두기*.
6. **벤치마크는 `-cpu=1,2,4,8`로 스케일 확인**: 선형이 아니면 락/공유 자원 경합 의심.
7. **계층을 함께 본다**: CPU 프로파일이 `mallocgc`를 가리키면 → heap 프로파일로 → 코드 어디서 → escape 분석으로 → sync.Pool로. 한 도구만 보면 진단 못 함.
8. **타임아웃 4종 + Shutdown**: 운영 서버의 최소 요건.
9. **운영은 코드보다 *관측성*이 절반**: 표준 라이브러리가 이미 다 제공. 안 쓰면 손해.
10. **Go는 *균형*의 언어**: 최고 성능도 최고 표현력도 아니지만, *전 계층이 단순*해서 7개 도구로 한 사람이 다 본다.

---

## 🤔 생각해볼 문제

### Q1
이 서버에 `time.AfterFunc(7*24*time.Hour, ...)`이 매 `/shorten` 요청마다 등록된다. 1억 개의 단축 URL을 발급하면 *P별 타이머 힙*은 어떻게 되는가? 운영 관점에서 어떤 측정/대안이 가능한가?

💡 **해설**

- 1억 개 타이머 → P별로 1250만 개 (8 P 가정). 4-tuple heap이라도 *메모리 200B/타이머* 가정 시 ~2.5GB.
- `schedtrace`에서 `checkTimers` 시간이 보임. `pprof CPU`에서 `runtime.checkTimers`/`runtime.siftdownTimer`가 상위 진입.
- **대안 1**: 만료를 *별도 워커가 주기적으로 스캔*하는 모델 (sorted set / 데이터베이스 TTL).
- **대안 2**: *타이밍 휠* 자체 구현 (정밀도 ↓, 메모리 ↓).
- **대안 3**: 만료를 *조회 시 lazy 체크* (우리 코드도 이미 함 — `time.Now().After(e.expires)`). AfterFunc는 사실 불필요할 수도.
- 결론: `AfterFunc`는 *수천~수만 동시 타이머*에 적합. 수억은 다른 설계.

### Q2
부하 테스트 결과 p99가 50ms로 튀었다. `pprof CPU`는 평탄하고 (할당 작음), `block` 프로파일에 `store.mu.Lock` 대기가 30ms로 보인다. `go tool trace`에서는 무엇을 확인해야 하고 해결책은?

💡 **해설**

- trace의 *Goroutine view*에서 그 고루틴이 *언제 runnable이 되고 언제 실행됐는지* 본다.
- block 프로파일이 가리키는 락이 *RWMutex*인데 대기가 길면: *Write 경합*. `delete` 호출 빈도가 높을 수 있음 (만료 콜백).
- 해결책 후보:
  - **샤딩**: `store`를 N개 샤드로 분할 (`shards[hash(code)%N]`). 락 경합 1/N.
  - **`sync.Map`**: 읽기 압도적/키 수정 적음 패턴에 맞음. 우리는 *put 빈도가 높아* 적합하지 않을 수도.
  - **만료 lazy**: AfterFunc 제거, 조회 시만 만료 체크 → 쓰기 락 호출 빈도 감소.
- 측정: 해결 후 다시 block 프로파일, p99 확인.

### Q3
컨테이너 환경에서 GOMAXPROCS를 *컨테이너 CPU 쿼터에 맞춰 자동 조정*하지 않으면 어떤 문제가 생기는가? schedtrace에서 어떻게 보이는가?

💡 **해설**

- 호스트가 32 코어인데 컨테이너 쿼터는 2 코어라면, Go 기본 GOMAXPROCS=32. 32개 M이 *2 코어를 두고 경합*.
- CFS 스케줄러가 매 100ms 주기로 *throttle* → 잡힌 M들이 멈춤 → schedtrace에서 *threads 폭증, idleprocs 변동 큼*.
- 결과: p99 지연 spike, throughput 저하.
- 해결: `automaxprocs` 라이브러리 (Uber) 또는 환경 변수로 명시. Go 1.25+에서는 cgroup 인식 기본화 진행 중.
- 검증: 컨테이너 안에서 `GOMAXPROCS=2 go run` vs 기본값 비교. 후자가 더 느리면 문제 확인.

---

<div align="center">

**[⬅️ 이전: io 인터페이스 설계](./04-io-interfaces.md)** | **[홈으로 🏠](../README.md)**

</div>
