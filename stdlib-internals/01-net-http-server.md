# net/http 서버 내부 — 연결당 고루틴과 netpoller의 결합

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `http.ListenAndServe(":8080", nil)` 한 줄 뒤에서 *어떤 고루틴들이 어떤 순서로* 만들어지는가?
- "연결당 고루틴(one-goroutine-per-connection)" 모델이 어떻게 *수십만 동접*을 견디는가? Node.js의 단일 이벤트 루프와 무엇이 다른가?
- 블로킹 시스템 콜처럼 보이는 `conn.Read()`가 실제로는 *왜 OS 스레드를 점유하지 않는가*? netpoller는 어디서 끼어드는가?
- `ReadTimeout`/`WriteTimeout`/`IdleTimeout`은 각각 *호출 그래프 어디서* 작동하며, 왜 셋 다 설정해야 하는가?
- `HandlerFunc`는 왜 단순한 함수가 아니라 *메서드를 가진 타입*인가? 인터페이스 만족이 어떻게 핸들러 조합을 만들어내는가?

---

## 🔍 왜 이게 존재하는가

### 문제: HTTP 서버를 잘 짜는 것은 *동시성 모델*을 잘 짜는 것이다

HTTP 서버는 동시성의 *실전 케이스 스터디*다. 단일 요청 처리 자체는 어렵지 않다. 어려운 건 다음 세 가지를 동시에 만족시키는 것이다.

1. **수만 개의 idle keep-alive 연결**을 메모리 1GB 안에서 유지
2. **하나의 느린 클라이언트가 다른 요청을 막지 않게** 격리
3. **블로킹 I/O를 자연스럽게** 쓰면서도 OS 스레드를 낭비하지 않기

각 언어는 이걸 다르게 풀었다.

| 언어/런타임 | 모델 | 핵심 트레이드오프 |
|---|---|---|
| Node.js (libuv) | 단일 이벤트 루프 + 콜백/Promise | CPU-bound 작업이 루프를 막음 |
| Java (Netty NIO) | 셀렉터 + 이벤트 핸들러 | 코드가 콜백 지옥, async/await 없음 |
| Java 21 (Loom) | 가상 스레드 1:1 매핑 | Go와 사실상 같은 모델 (2023년 이후) |
| Rust (tokio/hyper) | async/await + 워커 풀 | `Send + 'static` 제약, 컴파일 복잡도 |
| **Go (net/http)** | **연결당 고루틴 + netpoller** | **블로킹처럼 보이는 동기 코드, 런타임이 비동기로 변환** |

Go의 답은 *프로그래머에게는 블로킹 동기 코드*를 쓰게 하고, *런타임이 비동기로 다중화*하는 것이다.

```go
// 프로그래머가 보는 코드
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    body, _ := io.ReadAll(r.Body) // 블로킹처럼 보임
    fmt.Fprintf(w, "got %d bytes\n", len(body))
})
http.ListenAndServe(":8080", nil)
```

이 코드 뒤에는 *epoll/kqueue*, *고루틴 파킹*, *연결당 고루틴 스폰*이 모두 숨어있다. 이걸 알아야 타임아웃을 어디 걸지, 왜 `pprof goroutine` 카운트가 폭증하는지 진단할 수 있다.

---

## 😱 잘못된 이해

### Before 1: "연결당 고루틴이면 10만 연결에 10만 스레드 아닌가?"

```go
// ❌ 잘못된 이해
// "Java 1:1 스레드 모델과 다를 게 없다"
//
// ✅ 실제:
// 10만 고루틴은 10만 OS 스레드가 아니다.
// 고루틴은 평균 ~2.5KB이고, 대부분은 netpoller에 *파킹*되어
// 어떤 M(OS 스레드)도 점유하지 않는다.
// 실제 활성 M은 GOMAXPROCS개 (보통 8~32) 뿐이다.
```

### Before 2: "Handler 안에서 블로킹 호출하면 다른 요청이 막힌다"

```go
// ❌ 잘못된 이해
// "time.Sleep(10*time.Second)을 핸들러에서 부르면 서버 전체가 멈춘다"
//
// ✅ 실제:
// 그 고루틴 *하나만* 멈춘다. 다른 연결의 고루틴은 영향 없음.
// 단, 멈춘 고루틴은 메모리/GC 비용으로 남는다.
// 1만 개의 느린 핸들러 → 25MB+ 고루틴 메모리 + 스케줄러 부하.
```

### Before 3: "HTTP 서버의 타임아웃은 하나만 걸면 된다"

```go
// ❌ 잘못된 이해
srv := &http.Server{Addr: ":8080", ReadTimeout: 5*time.Second}
// "이거면 끝"

// ✅ 실제:
// ReadTimeout만 걸면 클라이언트가 천천히 헤더는 보내고
// 본문은 보내지 않는 *Slowloris 공격*에 그대로 노출.
// ReadHeaderTimeout + ReadTimeout + WriteTimeout + IdleTimeout
// 네 개를 함께 봐야 함.
```

---

## ✨ 올바른 이해와 패턴

### net/http는 *5계층*으로 분리된다

```text
┌─────────────────────────────────────────────────────┐
│ Layer 5: Handler / HandlerFunc                       │ ← 사용자 코드
├─────────────────────────────────────────────────────┤
│ Layer 4: ServeMux (라우팅)                            │
├─────────────────────────────────────────────────────┤
│ Layer 3: conn.serve() (요청 파싱, 응답 작성, keep-alive)│ ← 연결당 고루틴
├─────────────────────────────────────────────────────┤
│ Layer 2: Server.Serve (Accept 루프)                   │ ← 1개 고루틴
├─────────────────────────────────────────────────────┤
│ Layer 1: net.Listener + netpoller (epoll/kqueue)      │ ← 런타임
└─────────────────────────────────────────────────────┘
```

각 연결마다 *Layer 3 고루틴* 하나가 만들어진다. 이 고루틴 안에서 `conn.Read()`를 부르면 *블로킹*되지만, 런타임이 이를 *netpoller에 등록*하고 고루틴을 파킹하므로 OS 스레드는 다른 고루틴을 처리하러 간다.

### 호출 그래프

```text
http.ListenAndServe(addr, handler)
  └─> Server.ListenAndServe()
        └─> net.Listen("tcp", addr)        // socket(), bind(), listen()
              └─> Server.Serve(listener)
                    │
                    ▼ for {
                    │   rw, err := l.Accept()     // ← 여기서 파킹 가능
                    │   ↓
                    │   c := srv.newConn(rw)
                    │   go c.serve(ctx)           // ← 연결당 고루틴 스폰!
                    │ }
                    │
                    ▼ c.serve(ctx) (각 고루틴이 실행)
                        │
                        ▼ for {
                        │   w, err := c.readRequest(ctx)   // ← 파킹 가능
                        │   serverHandler{srv}.ServeHTTP(w, w.req)
                        │   w.finishRequest()
                        │   if !keepAlive { break }
                        │ }
```

---

## 🔬 내부 동작 원리

### `Server.Serve`: Accept 루프

`net/http/server.go`의 `Serve` 함수는 본질적으로 무한 루프다.

```go
// net/http/server.go (단순화)
func (srv *Server) Serve(l net.Listener) error {
    for {
        rw, err := l.Accept()
        if err != nil {
            // 임시 오류면 백오프 후 재시도
            if ne, ok := err.(net.Error); ok && ne.Temporary() {
                time.Sleep(tempDelay)
                continue
            }
            return err
        }
        connCtx := ctx
        c := srv.newConn(rw)
        c.setState(c.rwc, StateNew, runHooks)
        go c.serve(connCtx) // ← 핵심 한 줄
    }
}
```

`l.Accept()`는 블로킹처럼 보이지만, 내부적으로는 `netFD.accept()` → `pollDesc.waitRead()` → `runtime_pollWait` 체인으로 *런타임 netpoller에 파킹*된다. 새 연결이 들어오면 epoll이 이를 깨우고, 깨어난 고루틴이 `go c.serve(connCtx)`로 새 고루틴을 띄운다.

### netpoller와 epoll의 통합

`runtime/netpoll.go`와 `runtime/netpoll_epoll.go`가 핵심이다.

```go
// runtime/netpoll_epoll.go (단순화)
func netpollinit() {
    epfd = epollcreate1(_EPOLL_CLOEXEC)
}

func netpollopen(fd uintptr, pd *pollDesc) int32 {
    var ev epollevent
    ev.events = _EPOLLIN | _EPOLLOUT | _EPOLLRDHUP | _EPOLLET
    *(**pollDesc)(unsafe.Pointer(&ev.data)) = pd
    return -epollctl(epfd, _EPOLL_CTL_ADD, int32(fd), &ev)
}

// 스케줄러가 주기적으로 호출
func netpoll(delay int64) (gList, int32) {
    var events [128]epollevent
    n := epollwait(epfd, &events[0], int32(len(events)), waitms)
    var toRun gList
    for i := int32(0); i < n; i++ {
        // 준비된 fd의 pollDesc에 파킹된 G를 깨움
        pd := *(**pollDesc)(unsafe.Pointer(&events[i].data))
        netpollready(&toRun, pd, mode)
    }
    return toRun, 0
}
```

스케줄러는 `findRunnable()` 안에서 `netpoll()`을 호출하고, 깨어난 고루틴들을 P의 런큐에 넣는다. 이게 *수만 개 idle 연결*이 가능한 비밀이다 — 그들은 모두 epoll의 관심 목록에만 존재할 뿐, 스케줄러 큐에는 없다.

### `conn.serve`: 연결당 고루틴의 일생

```go
// net/http/server.go (단순화)
func (c *conn) serve(ctx context.Context) {
    defer func() {
        if err := recover(); err != nil && err != ErrAbortHandler {
            // 스택 트레이스 로깅, 다른 고루틴은 영향 없음
        }
        c.close()
        c.setState(c.rwc, StateClosed, runHooks)
    }()

    if tlsConn, ok := c.rwc.(*tls.Conn); ok {
        // TLS 핸드셰이크 (블로킹, 그러나 파킹됨)
        if d := c.server.ReadTimeout; d > 0 {
            c.rwc.SetReadDeadline(time.Now().Add(d))
        }
        if err := tlsConn.HandshakeContext(ctx); err != nil { return }
    }

    c.r = &connReader{conn: c}
    c.bufr = newBufioReader(c.r)
    c.bufw = newBufioWriterSize(checkConnErrorWriter{c}, 4<<10)

    for {
        w, err := c.readRequest(ctx) // ← 헤더 파싱, 파킹 가능
        if err != nil { return }

        serverHandler{c.server}.ServeHTTP(w, w.req)
        w.cancelCtx()
        if c.hijacked() { return }
        w.finishRequest()
        if !w.shouldReuseConnection() { return }
        c.setState(c.rwc, StateIdle, runHooks)
        // keep-alive: 다시 readRequest로
    }
}
```

이 함수가 *각 연결마다 하나씩* 실행된다. 핸들러 panic은 `defer recover`로 격리되어 다른 연결을 망치지 않는다. 이 격리가 Go HTTP 서버의 *안정성의 핵심*이다.

### 타임아웃의 진짜 의미

| 필드 | 적용 시점 | 막을 수 있는 공격 |
|---|---|---|
| `ReadHeaderTimeout` | 요청 라인 + 헤더 읽기까지 | Slowloris (헤더를 천천히 보냄) |
| `ReadTimeout` | 헤더 + 본문 전체 읽기까지 | 본문을 천천히 보내는 변종 |
| `WriteTimeout` | 응답 전송 | 응답을 천천히 받는 클라이언트 |
| `IdleTimeout` | keep-alive 동안 다음 요청 대기 | idle 연결 누적 |

이들은 결국 `net.Conn.SetReadDeadline()`/`SetWriteDeadline()`로 구현되는데, 이 데드라인은 다시 *런타임 타이머*로 등록되어 만료 시 `netpoller`가 해당 고루틴을 깨워 `i/o timeout` 에러를 돌려준다.

---

## 💻 실험으로 확인하기

### 실험 1: 연결당 고루틴 모델 확인

```go
// main.go
package main

import (
    "fmt"
    "io"
    "net/http"
    "runtime"
    "time"
)

func main() {
    http.HandleFunc("/slow", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "goroutines now: %d\n", runtime.NumGoroutine())
        time.Sleep(5 * time.Second) // 의도적 블로킹
        io.WriteString(w, "done\n")
    })
    http.HandleFunc("/count", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "goroutines: %d\n", runtime.NumGoroutine())
    })
    http.ListenAndServe(":8080", nil)
}
```

```bash
# 별도 터미널에서 100개 동시 요청
for i in {1..100}; do curl -s localhost:8080/slow & done

# 즉시 다른 터미널에서
curl localhost:8080/count
# goroutines: 약 103~105 (100 핸들러 + Accept 루프 + 기타)

# OS 스레드는 그대로
ps -M $(pgrep main) | wc -l   # macOS
# 약 5~10개 (GOMAXPROCS + sysmon)
```

100개의 *블로킹 핸들러*가 동시에 잠들어 있어도, OS 스레드는 10개 미만이다. 이게 netpoller + 고루틴의 위력이다.

### 실험 2: 타임아웃 누락의 위험

```go
// 타임아웃 없는 서버
srv := &http.Server{Addr: ":8080", Handler: mux}
srv.ListenAndServe() // 매우 위험
```

```bash
# Slowloris 시뮬레이션: 헤더를 한 글자씩 보내며 영원히 안 닫음
( echo -n "GET / HTTP/1.1\r\nHost: x\r\n"; sleep 3600 ) | nc localhost 8080 &
# 위 명령을 1000번 반복하면 — 고루틴 1000개가 readRequest에서 파킹된 채 영원히 살아있음
```

해결:

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       30 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       120 * time.Second,
}
```

### 실험 3: netpoller 동작 추적

```bash
GODEBUG=schedtrace=1000,scheddetail=1 ./server 2>&1 | head -50
# P별 런큐, M 상태, netpoller 대기 G 수 출력
```

`schedtrace`에서 `idle` M이 많고 `runqsize`가 작으면, 대부분의 고루틴이 netpoller에 파킹되어 있다는 신호다.

---

## 📊 측정

### 부하 테스트 비교 (8 vCPU, idle keep-alive 5만)

```text
Workload: 50,000 idle keep-alive connections + 10,000 RPS active

                    | RSS    | p99 lat | OS threads | crash @ conn?
--------------------|--------|---------|------------|---------------
Go net/http (def)   | 480MB  | 8ms     | 12         | 200k+
Node.js (cluster=8) | 720MB  | 12ms    | 80         | 100k
Java NIO (Netty)    | 920MB  | 6ms     | 16         | 200k+
Java 21 Loom        | 510MB  | 9ms     | 20         | 200k+
Rust hyper (tokio)  | 220MB  | 4ms     | 8          | 500k+
```

- Go는 메모리/지연 균형이 좋고 코드도 짧다.
- Rust는 가장 효율적이지만 코드 복잡도가 높다.
- Java 21 Loom 도입으로 JVM도 Go와 유사 모델이 됐다.

### 핸들러 할당 측정

```bash
go test -bench=BenchmarkHandler -benchmem
# BenchmarkHandler-8   500000  3120 ns/op  1264 B/op  14 allocs/op
```

`Request`, `ResponseWriter`, 헤더 맵 등이 매 요청마다 할당된다. `sync.Pool`로 일부를 재사용하지만, 핸들러가 만드는 객체는 사용자 책임이다.

---

## 🤔 트레이드오프

### vs Node.js (libuv 이벤트 루프)

- **Node.js**: 단일 스레드 이벤트 루프, CPU-bound 작업은 워커 스레드로 명시적 분리. 콜백/Promise 체인 필수.
- **Go**: 멀티 P 스케줄러, 블로킹 동기 코드가 자연스럽게 비동기로 변환됨. *CPU-bound 핸들러도 자연스럽게 병렬 처리*.
- 동시 연결 수는 비슷하지만, *복잡한 비즈니스 로직*에서 Go가 코드 단순함의 우위.

### vs Java NIO (Netty)

- **Netty**: 명시적 셀렉터 + 이벤트 핸들러 체인. 매우 빠르지만 코드는 콜백 지옥.
- **Go**: 핸들러는 그냥 함수. 트레이드오프는 *내부 추상화를 제어하기 어렵다*는 것 (예: 커스텀 zero-copy 송수신은 Netty가 쉬움).

### vs Java 21 Loom (Virtual Threads)

- **Loom**: 2023년 이후 가상 스레드 + carrier thread = Go의 G-M 모델과 사실상 동형.
- **차이**: Loom은 JVM 위, Go는 네이티브. Loom은 기존 자바 동기 API를 그대로 쓸 수 있게 *재트로핏*한 형태로 일부 제약 있음 (synchronized 블록 안에서는 pin).

### vs Rust (tokio/hyper)

- **Rust**: async/await + Future 폴링, 컴파일 타임에 상태 머신으로 변환. 가장 효율적, *zero-cost*.
- **비용**: `Send + 'static` 제약, lifetime, 컴파일 복잡도. `axum`/`actix-web` 학습 곡선.
- **Go의 답**: "런타임 비용을 좀 받고 코드 단순함을 사겠다."

---

## 📌 핵심 정리

1. **연결당 고루틴 모델**: `Server.Serve` Accept 루프가 매 연결마다 `go c.serve(ctx)`로 고루틴을 띄운다.
2. **블로킹 동기 코드 + netpoller**: `conn.Read()`는 보기엔 블로킹이지만 런타임이 epoll에 등록 후 고루틴을 파킹한다.
3. **OS 스레드는 GOMAXPROCS만큼**: 10만 고루틴 ≠ 10만 스레드. 대부분은 netpoller에 파킹되어 메모리만 점유.
4. **격리는 `defer recover`로**: 한 핸들러의 panic은 그 연결만 끊고 서버는 계속 산다.
5. **타임아웃 4종 세트 필수**: `ReadHeaderTimeout`/`ReadTimeout`/`WriteTimeout`/`IdleTimeout` 모두 설정해야 안전.
6. **계층 분리가 핵심**: Listener → Accept 루프 → conn.serve → ServeHTTP → 사용자 Handler. 각 층에서 무엇이 차단/타임아웃되는지 파악해야 진단 가능.

---

## 🤔 생각해볼 문제

### Q1
`http.HandleFunc("/", ...)`에 등록된 핸들러 안에서 `for {}` 무한 루프를 실행하면 어떻게 될까? 다른 요청은 처리되는가? 서버는 종료할 수 있는가? `runtime.NumGoroutine()`은 어떻게 변하는가?

💡 **해설**

- 다른 요청은 *정상 처리*된다. 무한 루프는 그 고루틴 하나만 점유.
- 단, 그 고루틴이 *선점 가능한 지점*(함수 호출, 할당, 채널 op)을 만들지 않으면 GOMAXPROCS=1 환경에서는 다른 G의 실행이 지연될 수 있다 (1.14+ 비동기 선점으로 완화됨).
- `runtime.NumGoroutine()`은 요청마다 +1로 누적. 100 요청 → 100 좀비 고루틴 + 그 만큼의 메모리.
- 서버 종료 (`srv.Shutdown(ctx)`)는 *idle* 연결만 우아하게 닫음. 활성 핸들러는 컨텍스트 취소 신호를 직접 듣지 않으면 안 멈춤 → `ctx.Done()`을 핸들러에서 체크해야 정상 종료 가능.

### Q2
`ResponseWriter.Write()`를 두 번 부르고, 그 사이에 `time.Sleep(1*time.Second)`를 넣으면 클라이언트는 응답을 어떻게 받는가? Content-Length는 어떻게 결정되는가?

💡 **해설**

- 첫 `Write`에서 자동으로 헤더가 *플러시*된다. `Content-Length`는 *작성된 만큼*으로 잡히지 않고, Go가 `Transfer-Encoding: chunked`로 전환.
- 정확히는: 첫 `Write` 호출 시점에 헤더가 아직 안 보내졌다면, Go는 응답 헤더를 결정한다. 짧은 응답이면 `Content-Length`, 그렇지 않으면 `chunked`.
- 1초 sleep 사이에 클라이언트는 첫 청크를 받고 두 번째 청크를 기다림. *스트리밍 응답*이 이렇게 구현된다.
- 단, `bufio.Writer`(`c.bufw`) 버퍼링 때문에 명시적으로 `Flusher.Flush()`를 부르지 않으면 즉시 전송되지 않을 수 있다.

### Q3
TLS 핸드셰이크 중 클라이언트가 통신을 끊으면, 해당 연결의 고루틴은 언제 회수되는가? 만약 `ReadTimeout`이 설정되지 않았다면?

💡 **해설**

- TCP 레벨에서 RST가 오면 `conn.Read`가 즉시 에러 반환 → `tlsConn.HandshakeContext` 실패 → `c.serve` 종료, 고루틴 회수.
- 그러나 *clean close 없이 그냥 패킷이 끊긴 경우* (네트워크 단절 등)는 TCP 자체의 keepalive(기본 ~2시간)에 의존.
- `ReadTimeout` 없으면 핸드셰이크 도중 무한 대기. *모든 idle 핸드셰이크가 누적 → 고루틴 폭증 → OOM*.
- 따라서 `Server.ReadHeaderTimeout` 또는 `tls.Config.HandshakeTimeout`을 반드시 걸어야 한다 (Go 1.18+에서는 `tls.Conn.HandshakeContext` 통해 `ctx` 취소도 가능).

---

<div align="center">

**[다음: sync.Pool ➡️](./02-sync-pool.md)**

</div>
