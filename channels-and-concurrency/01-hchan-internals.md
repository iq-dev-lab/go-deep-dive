# 채널 내부 — hchan 구조체로 본 송수신의 진실

> "채널은 마법이 아니다. 락과 원형 버퍼와 대기열, 단지 그것뿐이다."

---

## 🎯 핵심 질문

1. `make(chan int, 8)`을 호출하면 메모리에 정확히 무엇이 만들어지는가?
2. `ch <- v`는 항상 큐에 넣는가, 아니면 다른 고루틴에 직접 전달할 수도 있는가?
3. `hchan` 안의 `sendx`, `recvx`는 왜 두 개의 인덱스가 필요한가? 하나면 안 되는가?
4. 채널 연산이 락을 잡는데 왜 "동시성에 안전하다"고 자랑할 수 있는가?
5. nil 채널에 송신하면 왜 panic이 아니라 영구 block인가?

---

## 🔍 왜 이게 존재하는가

Go의 슬로건은 **"Don't communicate by sharing memory; share memory by communicating"** 이다. 이 문장이 실현되려면 "통신"이라는 추상이 필요했다. 그 추상이 채널이고, 채널을 구현하는 자료구조가 `hchan`이다.

```go
ch := make(chan int, 8)
go func() { ch <- 42 }()
v := <-ch
```

이 세 줄을 지원하기 위해 런타임이 만족해야 할 요구사항:

1. **타입 안전한 큐**: `chan int`에는 `int`만 들어가야 한다.
2. **다중 송신자/수신자**: N개의 고루틴이 동시에 들이쳐도 깨지지 않아야 한다.
3. **블로킹 의미론**: 버퍼가 차면 송신자가 잠들고, 비면 수신자가 잠든다.
4. **랑데부**: 언버퍼드의 경우 *값이 큐에 들렀다 가는 게 아니라* 한 고루틴 스택에서 다른 고루틴 스택으로 *직접* 복사돼야 한다.
5. **닫기 시 브로드캐스트**: `close(ch)` 한 번에 대기 중인 모두를 깨워야 한다.

`hchan`은 이 모두를 단 하나의 구조체와 하나의 락으로 처리한다.

---

## 😱 잘못된 이해

### Before 1: "채널은 큐다"

```go
// 멘탈 모델: ch <- v 는 항상 큐에 넣는 작업
// 실제: 수신 대기 중인 고루틴이 있다면 큐를 *완전히 우회*하고 그 고루틴 스택에 직접 쓴다
```

만약 채널이 단순 큐라면 언버퍼드 채널에서도 값이 *어디엔가* 잠시 보관돼야 한다. 그러나 `make(chan int)`는 `buf == nil`, `dataqsiz == 0`이다. 큐 자체가 없다. 그럼에도 작동하는 이유는 핸드오프(direct send) 때문이다.

### Before 2: "채널은 lock-free다"

흔한 오해다. 실제 `hchan`은 **`mutex` 하나로 보호되는 공유 자료구조**다. 락 경합이 일어나면 채널 처리량은 급격히 떨어진다. Go가 빠른 이유는 락이 없어서가 아니라, *임계 구역이 짧고 스케줄러가 효율적으로 다음 일을 던져주기 때문*이다.

### Before 3: "닫힌 채널에 수신하면 panic"

송신이 panic, 수신은 **제로값을 즉시 반환**한다. 이 비대칭은 "닫기 = 더 이상 값이 오지 않는다는 신호"를 수신자가 안전하게 감지할 수 있게 하기 위함이다.

---

## ✨ 올바른 이해와 패턴

채널 송신은 세 가지 경로 중 하나로 분기된다:

```
ch <- v 의 운명
├── 1. recvq에 수신 대기자 있음 → 그 고루틴 스택에 직접 memmove, 깨움 (큐 우회)
├── 2. buf에 빈 슬롯 있음        → buf[sendx]에 복사, sendx++ (원형)
└── 3. 둘 다 아님               → 현재 고루틴을 sendq에 추가, gopark
```

수신도 거울처럼:

```
v := <-ch 의 운명
├── 1. sendq에 송신 대기자 있음 → 송신자 스택에서 직접 복사 (또는 buf에서 받고 sendq 한 명을 buf에 넣음)
├── 2. buf에 데이터 있음        → buf[recvx]에서 복사, recvx++
└── 3. 둘 다 아님               → 현재 고루틴을 recvq에 추가, gopark
```

### hchan 다이어그램

```
┌───────────────────────── hchan ──────────────────────────┐
│ qcount     uint        ← 현재 큐에 든 원소 수            │
│ dataqsiz   uint        ← 버퍼 용량 (언버퍼드면 0)       │
│ buf        unsafe.Ptr  ─┐                                │
│ elemsize   uint16       │                                │
│ closed     uint32       │                                │
│ elemtype   *_type       │                                │
│ sendx      uint  ───┐   │   ┌─ 원형 버퍼 (dataqsiz 슬롯) ┐│
│ recvx      uint  ─┐ │   └─→ │ [0][1][2][3][4][5][6][7]  ││
│ recvq      waitq │ │       └────────────────────────────┘│
│ sendq      waitq │ │            ▲          ▲             │
│ lock       mutex │ │            recvx      sendx         │
└──────────────────┼─┼────────────────────────────────────┘
                   │ │
                   │ └─→ sendq: 송신 대기 고루틴들 (sudog 연결 리스트)
                   │      g1 → g2 → g3                       
                   └───→ recvq: 수신 대기 고루틴들              
                          g4 → g5
```

`sendx`와 `recvx`가 둘 다 필요한 이유: 원형 버퍼이기 때문에 "다음에 쓸 위치"와 "다음에 읽을 위치"는 다르다. 둘이 같아지면 buf는 비었거나(직전 동작이 recv) 가득 찼다(직전 동작이 send). 이걸 구분하려고 `qcount`가 따로 있다.

---

## 🔬 내부 동작 원리

`runtime/chan.go`에서 가져온 핵심.

### hchan 정의

```go
// runtime/chan.go (요약)
type hchan struct {
    qcount   uint           // 큐의 데이터 개수
    dataqsiz uint           // 원형 큐의 크기 (== 버퍼 용량)
    buf      unsafe.Pointer // dataqsiz 개의 원소를 담는 배열
    elemsize uint16
    closed   uint32
    elemtype *_type         // 원소 타입
    sendx    uint           // 다음 송신 인덱스
    recvx    uint           // 다음 수신 인덱스
    recvq    waitq          // 수신 대기 고루틴들
    sendq    waitq          // 송신 대기 고루틴들
    lock     mutex          // 전체를 보호
}

type waitq struct {
    first *sudog
    last  *sudog
}
```

`sudog`는 "고루틴이 어떤 동기화 객체에 대기하고 있다"는 사실을 표현하는 노드다. 한 고루틴이 여러 select case로 동시에 대기할 수 있으므로 g와 sudog는 1:N이다.

### chansend의 분기

```go
// runtime/chan.go chansend (대폭 요약)
func chansend(c *hchan, ep unsafe.Pointer, block bool, ...) bool {
    if c == nil {
        if !block { return false }
        gopark(nil, nil, waitReasonChanSendNilChan, ...)
        throw("unreachable")
    }
    lock(&c.lock)

    if c.closed != 0 {
        unlock(&c.lock)
        panic(plainError("send on closed channel"))
    }

    // 분기 1: 수신 대기자가 있으면 직접 전달
    if sg := c.recvq.dequeue(); sg != nil {
        send(c, sg, ep, func() { unlock(&c.lock) }, 3)
        return true
    }

    // 분기 2: 버퍼에 자리가 있으면 큐잉
    if c.qcount < c.dataqsiz {
        qp := chanbuf(c, c.sendx)
        typedmemmove(c.elemtype, qp, ep)
        c.sendx++
        if c.sendx == c.dataqsiz { c.sendx = 0 }
        c.qcount++
        unlock(&c.lock)
        return true
    }

    // 분기 3: 블록
    if !block { unlock(&c.lock); return false }
    gp := getg()
    mysg := acquireSudog()
    mysg.elem = ep
    mysg.g = gp
    c.sendq.enqueue(mysg)
    gopark(chanparkcommit, unsafe.Pointer(&c.lock), waitReasonChanSend, ...)
    // 깨어났을 때 — 누군가 우리 값을 가져갔거나 채널이 닫혔다
    ...
}
```

핵심은 `send(c, sg, ep, ...)`. 이 함수는 수신 대기 중인 고루틴의 *스택에 있는 변수*에 직접 `typedmemmove` 한다. buf를 거치지 않는다. 이게 언버퍼드 채널이 동작하는 비밀이다.

### chanrecv의 거울 구조

```go
func chanrecv(c *hchan, ep unsafe.Pointer, block bool) (selected, received bool) {
    if c == nil { gopark(...); throw("unreachable") }
    lock(&c.lock)

    if c.closed != 0 && c.qcount == 0 {
        unlock(&c.lock)
        if ep != nil { typedmemclr(c.elemtype, ep) }  // 제로값
        return true, false
    }

    if sg := c.sendq.dequeue(); sg != nil {
        // 송신 대기자가 있다 — 두 경우
        //   (a) 버퍼 없음: 송신자 스택에서 직접 복사
        //   (b) 버퍼 있음(가득 참): buf[recvx]에서 받고, 송신자 값을 buf[sendx]에 넣음
        recv(c, sg, ep, func() { unlock(&c.lock) }, 3)
        return true, true
    }

    if c.qcount > 0 { /* buf에서 꺼냄 */ }

    // 블록
    ...
}
```

`closeChan`은 `c.recvq`의 모두를 깨워 제로값을 받게 하고, `c.sendq`의 모두를 깨워 `panic("send on closed channel")` 시킨다.

---

## 💻 실험으로 확인하기

### 실험 1: 핸드오프 vs 큐잉

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
)

func main() {
    runtime.GOMAXPROCS(1) // 결정적 관찰
    ch := make(chan int) // 언버퍼드
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        v := <-ch
        fmt.Println("받음:", v)
    }()
    runtime.Gosched() // 수신자를 recvq에 등록시킨다
    ch <- 42          // 분기 1로 가야 한다 (직접 전달)
    wg.Wait()
}
```

### 실험 2: 채널 크기와 sendx/recvx 회전

```go
func main() {
    ch := make(chan int, 3)
    for i := 0; i < 3; i++ { ch <- i }     // sendx: 0→1→2→0
    <-ch; <-ch                              // recvx: 0→1→2
    ch <- 100; ch <- 200                    // sendx: 0→1→2
    close(ch)
    for v := range ch { fmt.Println(v) }    // 2, 100, 200 순으로
}
```

원형 버퍼라서 송신 순서는 보존되지만 메모리상 인덱스는 회전한다.

### 실험 3: race detector로 잘못된 멘탈 모델 확인

```bash
go run -race main.go
GODEBUG=schedtrace=100,scheddetail=1 go run main.go
```

`schedtrace`는 P/M/G 상태를 100ms마다 덤프한다. 채널 대기 중인 G는 `waiting` 상태로 나타난다.

---

## 📊 측정

벤치마크는 단순한 ping-pong:

```go
func BenchmarkChan(b *testing.B) {
    ch := make(chan int, 1)
    for i := 0; i < b.N; i++ { ch <- i; <-ch }
}
```

| 채널 형태 | 한 사이클 비용 | 비고 |
|----------|--------------|------|
| `make(chan int, 1)` 단일 고루틴 | ~30 ns | 락 잡고 풀고, 한 명만 경쟁하므로 빠르다 |
| `make(chan int)` 두 고루틴 핸드오프 | ~150 ns | gopark/goready, 스케줄러 비용 포함 |
| `make(chan int, 1024)` 1 producer / 1 consumer | ~25 ns | 버퍼 덕에 동기화 빈도 감소 |
| 16 producer / 16 consumer | ~400 ns | 락 경합 — 같은 hchan.lock 두고 32명이 다툼 |

락 경합이 심해지면 `mutex spin → futex 대기 → 깨움` 비용이 지배한다. 핵심 통찰: **채널을 데이터 파이프로 쓰면(낮은 빈도, 큰 메시지) 빠르고, 카운터처럼 쓰면(높은 빈도, 작은 메시지) 느리다**.

---

## 🤔 트레이드오프

| 언어/모델 | 핵심 추상 | hchan과의 차이 |
|-----------|---------|----------------|
| Rust `std::sync::mpsc` | 다중 송신자 / 단일 수신자 | 타입 시스템(Send/Sync)이 데이터 경쟁을 컴파일 타임에 차단. 런타임 구조는 비슷한 락+큐. |
| Erlang/Elixir | 프로세스 메일박스 | 액터마다 자기 큐가 있어 송신자는 절대 안 막힘(메모리만 있다면). 백프레셔는 직접 구현. |
| Java `BlockingQueue` | ReentrantLock + Condition | 거의 동일한 구조. 차이는 Go의 *경량 고루틴* — 큐에 1만 명이 대기해도 OS 자원은 거의 안 듦. |
| Kotlin Channel | suspend 기반 | 코루틴이 await에서 잠드는 메커니즘이 다름(컴파일러 변환). 의미론은 Go와 거의 동일. |
| CSP 이론 | 순수 동기 랑데부 | 언버퍼드 채널이 이 모델. Go는 버퍼드를 허용해 *유연성*과 *데드락 가능성*을 둘 다 늘렸다. |

Go의 선택: **하나의 락 + 하나의 원형 버퍼 + 두 개의 대기열**이라는 *최소한의 구조*로 동기·비동기·브로드캐스트(close)를 다 처리한다. 단순함의 대가는 단일 락 경합.

---

## 📌 핵심 정리

- `hchan`은 락, 원형 버퍼, 송수신 대기열로 구성된 *공유 가변* 자료구조다.
- 송신은 세 분기: **수신 대기자 직접 전달 / 버퍼 큐잉 / 자기 블록**.
- 언버퍼드 채널은 buf가 없고 항상 분기 1 또는 분기 3.
- `sendx`/`recvx`는 원형 버퍼 인덱스, `qcount`는 가득참/비어있음 구분용.
- nil 채널 송수신은 `gopark(...nilChan)`로 **영구 block** — panic이 아니다.
- 닫힌 채널: 송신 panic, 수신은 제로값 즉시 반환. close는 *대기자 전체 깨움*.

---

## 🤔 생각해볼 문제

**Q1.** `make(chan struct{}, 0)`와 `make(chan struct{}, 1)`은 시그널링 용도로 자주 쓰인다. 둘의 차이를 `hchan` 관점에서 설명하라.

💡 *해설*: 전자는 `dataqsiz == 0`이므로 송신자는 **수신자가 recvq에 있을 때까지 무조건 블록**한다. 즉 송신 시점에 수신자가 살아있다는 것을 보장받는다. 후자는 `dataqsiz == 1`이므로 첫 송신은 buf에 들어가고 즉시 반환된다. 수신자가 없어도 송신이 성공한다 — *비동기 신호*. "이미 신호를 보냈다는 사실을 수신자가 늦게 알아도 된다"면 후자가, "수신자가 받았는지 확인해야 한다"면 전자가 옳다.

**Q2.** 한 hchan에 100개의 고루틴이 송신 시도, 100개가 수신 시도 중이라면 `hchan.lock` 경합으로 처리량이 떨어진다. 이를 줄이는 자료구조적 아이디어는?

💡 *해설*: 샤딩이다. N개의 hchan을 만들고 해시로 분배하면 각 락은 N분의 1만큼만 경합한다. 단, 수신자 입장에서 "어느 채널에 다음 값이 올지 모름" 문제가 생기므로 select 또는 fan-in 패턴이 필요하다. Java의 `Disruptor`는 락 자체를 없애고 cache-line padding된 시퀀스 번호로 처리하는 또 다른 길이다. Go는 단순성을 택했다.

**Q3.** `close(ch)`가 호출됐는데 sendq에 송신 대기 고루틴이 있다면 어떻게 되는가? 코드 차원에서 추적하라.

💡 *해설*: `closechan`은 락을 잡고 `c.closed = 1`을 세팅한 뒤, `c.recvq`의 모든 sudog를 꺼내 깨운다(받는 쪽은 제로값을 받음). 그다음 `c.sendq`의 모든 sudog도 꺼내 깨우는데, 깨어난 송신 고루틴은 자신이 닫힌 채널로 보내려 했음을 알고 `panic("send on closed channel")`을 일으킨다. 그래서 "닫기 전에 송신자들을 멈추는 것"이 송신자 책임이라는 관용구가 생긴다. 흔한 패턴: 송신자 측에 `done <-chan struct{}`를 같이 넘겨 종료를 협의한다.

---

<div align="center">

**[다음: 버퍼드 vs 언버퍼드 ➡️](./02-buffered-vs-unbuffered.md)**

</div>
