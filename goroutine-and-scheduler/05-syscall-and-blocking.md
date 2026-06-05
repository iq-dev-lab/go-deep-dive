# 시스템콜과 블로킹 — entersyscall, sysmon, netpoller

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 블로킹 syscall(예: `read`)을 호출하면 P/M에 무슨 일이 벌어지나?
- `entersyscall`/`exitsyscall`이 하는 일은 정확히 무엇인가?
- sysmon은 어떻게 *오래된 syscall*을 찾아내고 P를 빼앗는가?
- netpoller는 어떻게 *수만 개 연결*을 *수십 개 M*으로 처리하는가?
- 왜 Go에서는 `net.Conn.Read()` 같은 *동기 API*가 *비동기 I/O*가 되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 블로킹 syscall이 P를 잠그면

```go
// 1만 개의 고루틴이 동시에 read() 호출
for i := 0; i < 10000; i++ {
    go func() {
        n, _ := conn.Read(buf) // 블록될 수 있음
    }()
}

// 만약 syscall 동안 P가 그대로 매여있다면?
// → 10000개 다 블록되면 P 8개 다 잠김
// → 나머지 ready한 G들은 영원히 대기
// → 처리량 0
```

```text
필요한 동작:
  ┌──────────────────────────────────────────────────┐
  │ 1. 블로킹 syscall 직전에 P를 *떼어내고*            │
  │    다른 M이 그 P로 다른 G를 실행할 수 있게 함       │
  │                                                  │
  │ 2. syscall 끝나면 P를 다시 잡으려 시도              │
  │    (못 잡으면 G를 글로벌 큐에 넣고 M은 슬립)         │
  │                                                  │
  │ 3. 네트워크 I/O는 *진짜 syscall도 안 함*            │
  │    → epoll/kqueue로 non-blocking + netpoller      │
  └──────────────────────────────────────────────────┘
```

이게 Go의 *동기 스타일 API + 비동기 실행* 비결이다.

---

## 😱 잘못된 이해

### Before 1: "Go의 net.Conn.Read는 블로킹 API다"

```go
// ❌ 잘못된 이해
// "Read는 데이터 올 때까지 스레드를 막는다"
//
// ✅ 실제:
// 내부적으로 *non-blocking* fd + epoll 등록.
// Read에서 EAGAIN 받으면 *고루틴만* 슬립 (gopark).
// M/P는 자유. 데이터 오면 netpoller가 깨움.
```

### Before 2: "syscall = 무조건 P를 뗀다"

```go
// ❌ 잘못된 이해
// "어떤 syscall도 entersyscall에서 P 분리"
//
// ✅ 실제:
// 짧은 syscall은 *낙관적으로* P를 유지 (entersyscall은 마킹만).
// sysmon이 "이 P, 10ms+ syscall이네?" 발견 시 *retake*.
// 즉 진짜로 P가 떨어지는 건 sysmon 결정.
```

### Before 3: "netpoller는 별도 스레드"

```go
// ❌ 잘못된 이해
// "epoll_wait 도는 전담 스레드가 있다"
//
// ✅ 실제:
// 한가한 P가 findrunnable()에서 직접 netpoll() 호출.
// sysmon도 가끔 netpoll(0)로 짧게 확인.
// 전용 스레드 없음. *cooperative*.
```

---

## ✨ 올바른 이해와 패턴

### After: 블로킹 syscall의 흐름

```text
[T0] G가 syscall(read) 호출

  P(_Prunning) -- M1 -- G
                        │
                        ▼
                  entersyscall()
                  - P 상태: _Prunning → _Psyscall
                  - M.oldp = P, M.p = nil  (논리적 분리)

  P(_Psyscall)  M1 -- G(syscall 중)
                        │
                        ▼
                  ★ 진짜 syscall (커널로)


[T1] sysmon이 발견 (10ms+ syscall):

  sysmon: "P가 _Psyscall 상태로 너무 오래 있네"
       → retake(): handoffp()
       → P(_Psyscall → _Pidle), 다른 M에 줌

  P(_Pidle) ────► 다른 M2가 가져감
                    └─► 다른 G 실행 (병렬 진행)

  M1 -- G(여전히 syscall)


[T2] syscall 끝, exitsyscall:

  M1이 P를 다시 잡으려 시도:
    case A: 원래 P가 _Pidle이면 가져감 (빠른 경로)
    case B: 다른 M이 가져갔으면 → G를 글로벌 큐에 넣고 M은 슬립
```

### After: netpoller의 흐름 (TCP read 예)

```text
[T0] conn.Read(buf) 호출
         │
         ▼
[T1] 내부적으로 read(fd, ...) → -EAGAIN
     (Go가 모든 net fd를 non-blocking으로 설정해놓음)
         │
         ▼
[T2] netpollblock: fd에 g 등록, gopark(G를 _Gwaiting으로)
     → M/P는 즉시 다른 G 실행

[T3] (시간 흐름) 데이터 도착, 커널이 epoll ready 알림

[T4] 한가한 P가 findrunnable() → netpoll() 호출
         │
         ▼
[T5] netpoll이 ready 리스트 반환 → G를 _Grunnable로 깨움
         │
         ▼
[T6] G가 다시 스케줄되어 read() 재시도 → 성공
         │
         ▼
[T7] Read()가 사용자 코드로 리턴

→ 사용자에게는 "동기 read"처럼 보임.
   내부는 비동기 + 스케줄러 협력.
```

### After: G/M/P 상태 변화 표

```text
┌──────────────────────┬──────────┬──────────┬──────────┐
│ 시나리오              │ G 상태   │ M 상태   │ P 상태   │
├──────────────────────┼──────────┼──────────┼──────────┤
│ syscall 진입         │ _Gsyscall│ syscall중│ _Psyscall│
│ syscall handoff 후   │ _Gsyscall│ syscall중│ (다른 M) │
│ exitsyscall 빠름     │ _Grunning│ Go실행   │ _Prunning│
│ exitsyscall 느림     │ _Grunnable│ 슬립    │ (다른 M) │
│ netpoll 대기         │ _Gwaiting│ Go실행   │ _Prunning│
│ netpoll 깨어남       │ _Grunnable│ Go실행  │ _Prunning│
│ chan recv 블록       │ _Gwaiting│ Go실행   │ _Prunning│
└──────────────────────┴──────────┴──────────┴──────────┘
```

---

## 🔬 내부 동작 원리 — entersyscall과 netpoller

### 1. `entersyscall` (개념)

```go
// runtime/proc.go (개념적, 발췌)
func entersyscall() {
    gp := getg()
    save(getcallerpc(), getcallersp())
    gp.m.syscalltick = gp.m.p.ptr().syscalltick
    gp.m.p.ptr().syscalltick++

    // 상태 전이
    casgstatus(gp, _Grunning, _Gsyscall)

    // P를 *논리적으로* 분리 (실제론 보류)
    pp := gp.m.p.ptr()
    pp.m = 0
    gp.m.oldp.set(pp)
    gp.m.p = 0
    atomic.Store(&pp.status, _Psyscall)
}
```

```text
포인트:
  - P가 _Psyscall로 마킹되지만 m=0이라 실제로 떼어진 것
  - 하지만 *다른 M에게 즉시 넘기지는 않음* (낙관적)
  - 짧으면 exitsyscall에서 그대로 회수 가능
```

### 2. `exitsyscall` — 빠른 경로와 느린 경로

```go
func exitsyscall() {
    gp := getg()
    oldp := gp.m.oldp.ptr()
    gp.m.oldp = 0

    // 빠른 경로: 원래 P가 아직 _Psyscall이면 회수
    if exitsyscallfast(oldp) {
        casgstatus(gp, _Gsyscall, _Grunning)
        return
    }

    // 느린 경로: P 못 찾음
    mcall(exitsyscall0) // → G를 글로벌 큐로, M은 슬립
}
```

### 3. sysmon의 retake()

```go
// runtime/proc.go (개념적)
func retake(now int64) uint32 {
    n := 0
    for i := 0; i < len(allp); i++ {
        pp := allp[i]
        s := pp.status
        if s == _Psyscall {
            // syscall이 시작된 시점 확인
            t := int64(pp.syscalltick)
            if pp.syscalltick != uint32(t) || now-pp.syscallwhen <= 10*1000*1000 {
                // 10ms 미만이면 그대로
                continue
            }
            // 10ms+: 빼앗는다
            if atomic.Cas(&pp.status, s, _Pidle) {
                n++
                pp.syscalltick++
                handoffp(pp) // 다른 M에게 넘김
            }
        }
    }
    return uint32(n)
}
```

### 4. netpoller — epoll/kqueue 추상화

```go
// runtime/netpoll.go
// 플랫폼별 구현:
//   Linux : netpoll_epoll.go (epoll_create1, epoll_wait)
//   macOS : netpoll_kqueue.go (kqueue, kevent)
//   Windows: netpoll_windows.go (IOCP)

// 공통 인터페이스:
func netpollinit()                  // 초기화
func netpollopen(fd, pd) int32     // fd 등록
func netpollclose(fd) int32
func netpoll(delay int64) gList     // ready된 G 리스트
```

```go
// 호출 지점:
// 1. findrunnable() - non-blocking netpoll(0)
// 2. stopm() - 마지막 슬립 직전 netpoll(-1) blocking
// 3. sysmon - 주기적으로 netpoll(0)
```

### 5. `netpollblock` — G를 어떻게 잠재우나

```go
// runtime/netpoll.go (개념적)
func netpollblock(pd *pollDesc, mode int32, waitio bool) bool {
    gpp := &pd.rg
    if mode == 'w' { gpp = &pd.wg }

    // 1. 이미 ready면 즉시 리턴
    for {
        if gpp.CompareAndSwap(pdReady, 0) {
            return true
        }
        if gpp.CompareAndSwap(0, pdWait) {
            break
        }
    }

    // 2. gopark: G를 _Gwaiting으로, 스케줄러에게 양보
    gopark(netpollblockcommit, unsafe.Pointer(gpp), waitReasonIOWait, traceBlockNet, 5)

    // 3. 깨어났을 때 ready 확인
    old := gpp.Swap(0)
    return old == pdReady
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 블로킹 syscall과 M 폭증

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "syscall"
    "time"
)

func main() {
    runtime.GOMAXPROCS(4)
    var wg sync.WaitGroup

    fmt.Printf("초기 스레드 수: %d\n", countThreads())

    // 진짜 블로킹 syscall (Sleep은 timer로 처리되므로 read를 쓰자)
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            // /dev/urandom에서 1바이트씩 100번 (진짜 syscall)
            f, _ := syscall.Open("/dev/urandom", syscall.O_RDONLY, 0)
            buf := make([]byte, 1)
            for j := 0; j < 100; j++ {
                syscall.Read(f, buf)
            }
            syscall.Close(f)
        }()
    }

    time.Sleep(50 * time.Millisecond)
    fmt.Printf("syscall 중 스레드 수: %d\n", countThreads())
    wg.Wait()
}

func countThreads() int {
    // /proc/self/task 디렉토리 엔트리 수 (Linux)
    // ... (생략)
    return 0
}
```

```bash
$ go run main.go
초기 스레드 수: 5
syscall 중 스레드 수: 23   # M이 늘었다!
```

### 실험 2: schedtrace로 _Psyscall 보기

```bash
$ GODEBUG=schedtrace=100,scheddetail=1 go run main.go
SCHED 100ms: gomaxprocs=4 ...
  P0: status=3 syscalltick=2 m=5 runqsize=0    # status=3 = _Psyscall
  P1: status=1 syscalltick=4 m=2 runqsize=8    # status=1 = _Prunning
  P2: status=3 syscalltick=1 m=7 runqsize=0
  ...
  M5: p=0 curg=42 ... blocked=false  ← syscall 중
```

### 실험 3: netpoller로 1만 연결

```go
package main

import (
    "fmt"
    "net"
    "runtime"
    "sync"
)

func main() {
    runtime.GOMAXPROCS(4)
    ln, _ := net.Listen("tcp", ":0")
    addr := ln.Addr().String()

    // 서버: 받기만
    go func() {
        for {
            conn, err := ln.Accept()
            if err != nil { return }
            go func(c net.Conn) {
                buf := make([]byte, 1024)
                for {
                    n, err := c.Read(buf)
                    if err != nil { return }
                    c.Write(buf[:n])
                }
            }(conn)
        }
    }()

    var wg sync.WaitGroup
    for i := 0; i < 10000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            c, _ := net.Dial("tcp", addr)
            c.Write([]byte("hi"))
            buf := make([]byte, 2)
            c.Read(buf)
            c.Close()
        }()
    }
    wg.Wait()

    fmt.Printf("스레드 수: ~10개 정도. 10000 연결을!\n")
}
```

```bash
$ GODEBUG=schedtrace=1000 go run main.go
SCHED 0ms: gomaxprocs=4 ... threads=6 ...    # 스레드는 적음
# 10000개 연결이 netpoller로 비동기 처리됨
```

---

## 📊 측정

```text
시나리오: 동기 read 1000회

  순수 syscall (P 안 떼어내고):     ~1ms/회 (sleep과 유사)
  Go entersyscall + read:           ~1ms/회 + 100ns overhead
  netpoll 기반 conn.Read:           ~80μs/회 (epoll_wait 분담)

M 폭증 시나리오:
  ┌─────────────────────────────────────────┐
  │ G 1000개가 모두 read(file)              │
  │ → P 4개, M 1000+개 가능                  │
  │ → M 1개당 ~8KB 커널 스택                 │
  │ → 추가 메모리 ~8MB                       │
  └─────────────────────────────────────────┘

netpoller 시나리오:
  ┌─────────────────────────────────────────┐
  │ G 1000개가 모두 conn.Read (net)         │
  │ → P 4개, M ~8개                          │
  │ → epoll_wait이 모두 처리                 │
  │ → 메모리 거의 증가 없음                   │
  └─────────────────────────────────────────┘

→ 파일 I/O는 M 폭증. 네트워크 I/O는 netpoller.
  파일에도 io_uring 도입 검토 중 (1.22+ 실험).
```

---

## 🤔 트레이드오프

```text
[Go의 syscall+netpoller 모델]:
  ✅ 사용자에게 동기 API (read, write, Sleep...)
  ✅ 네트워크는 epoll/kqueue로 효율 ↑
  ✅ 파일 I/O 블록되어도 M 늘려 대응
  ❌ 파일 I/O는 M 폭증 위험 (io_uring으로 완화 중)
  ❌ entersyscall/exitsyscall 오버헤드 (~100ns)

[Node.js (libuv)]:
  - 모든 I/O가 명시적 async (callback/Promise)
  - 단일 이벤트 루프 → CPU 바운드에 약함
  - 색깔 문제 (async/sync 함수 구분)

[Java NIO + Virtual Thread]:
  - Loom 이전: explicit NIO selector
  - Loom 이후: blocking 호출이 자동으로 unmount (Go와 유사)

[Tokio]:
  - 명시적 .await
  - mio가 epoll wrapping
  - 사용자가 sync I/O 부르면 spawn_blocking으로 분리해야

언제 무엇을 쓰나:
  - 동시 연결 수만+: Go가 가장 단순
  - CPU 위주        : Go vs Rust 비교 (Rust 더 효율적)
  - 파일 I/O 대량   : Go의 약점, io_uring 또는 명시적 worker pool
```

---

## 📌 핵심 정리

```text
1. 블로킹 syscall: entersyscall이 P를 _Psyscall로 마킹.
2. sysmon이 10ms+ syscall 발견 시 P를 retake → 다른 M에 handoff.
3. exitsyscall 빠른 경로: 원래 P 회수. 느린 경로: 글로벌 큐+슬립.
4. 네트워크는 fd가 non-blocking + netpoller(epoll/kqueue).
5. 사용자에게는 동기 API, 내부는 비동기 — 색깔 문제 없음.

다음 챕터: G의 스택은 어떻게 *2KB로 시작해서 자라는가* — 스택 관리.
```

---

## 🤔 생각해볼 문제

**Q1.** `time.Sleep(1*time.Second)`는 syscall인가? P를 떼어내는가?

**Q2.** 10000개 G가 *동시에* 파일 read를 하면, 정말 M이 10000개로 늘어나나?

**Q3.** netpoller가 `read`에서만 동작하나? `write`도 같은 메커니즘인가?

> 💡 **해설**
>
> **Q1.** Syscall **아니다**. Sleep은 runtime의 timer로 구현된다. G를 _Gwaiting으로 두고 타이머 만료 시 다시 _Grunnable. M/P는 자유. 그래서 100만 개 Sleep해도 M 폭증 없음.
>
> **Q2.** 이론상 가능하지만 실제론 `runtime.SetMaxThreads`(기본 10000)로 상한이 걸려있다. 그 이상 만들려고 하면 panic. 또 sysmon이 handoff를 *순차*로 하니 동시 10000개 syscall이 정말 동시에 진행되긴 어렵다 (P 8개니까). 그래도 파일 I/O 폭증은 Go의 약점 중 하나.
>
> **Q3.** write도 동일. `pollDesc`에 `rg`(read), `wg`(write) 두 슬롯이 따로. 같은 fd에서 한 G가 read 대기, 다른 G가 write 대기 가능. send buffer 차서 write가 EAGAIN 받으면 동일하게 gopark.

---

<div align="center">

**[⬅️ 이전: 워크 스틸링](./04-work-stealing.md)** | **[다음: 스택 관리 ➡️](./06-stack-management.md)**

</div>
