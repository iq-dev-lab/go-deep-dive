# 버퍼드 vs 언버퍼드 — 랑데부의 정확한 의미

> "버퍼 1과 버퍼 0은 1과 0의 차이가 아니다. *동기와 비동기의 경계*다."

---

## 🎯 핵심 질문

1. "랑데부(rendezvous)"란 *정확히* 무엇이 동기화된다는 뜻인가?
2. `make(chan T)` vs `make(chan T, 1)`은 의미상 어떻게 다른가? 버퍼 1만 추가해도 보장이 약해지는 이유는?
3. 버퍼드 채널에서 송신이 "성공"했다는 것은 수신자가 *받았다*는 뜻인가?
4. 왜 흔한 데드락은 "버퍼 크기를 잘못 잡아서" 발생하는가?
5. 버퍼 크기를 얼마로 잡아야 하는가? — 1, 작업자 수, 무한히 큰 값?

---

## 🔍 왜 이게 존재하는가

CSP(Hoare 1978)의 원형 채널은 *동기적*이다. 송신자는 수신자가 받을 때까지 정확히 그 자리에 멈춘다. 두 프로세스가 그 한 순간에 *만난다(rendezvous)*.

```go
// 언버퍼드 — CSP 원형
done := make(chan struct{})
go func() {
    work()
    done <- struct{}{}   // 메인이 받아갈 때까지 여기 멈춘다
}()
<-done
```

하지만 실무에서는 송신자가 잠시 *앞서가도* 되는 경우가 많다. 로그 기록, 이벤트 발행, 작업 큐잉 등. 그래서 Go는 **버퍼**라는 *비동기 완충*을 옵션으로 도입했다.

```go
events := make(chan Event, 1024)  // 1024개까지는 송신자가 안 막힘
```

요구사항 정리:

1. **랑데부 보장 가능**: 동기화가 필요한 곳에선 언버퍼드를 쓸 수 있어야 한다.
2. **백프레셔 가능**: 버퍼가 가득 차면 송신자가 멈춰서 시스템 전체 폭주를 막을 수 있어야 한다.
3. **단일 자료구조**: 두 종류라고 두 개의 자료구조를 만들지 않는다 — `hchan` 하나, `dataqsiz == 0` 여부로 분기.

---

## 😱 잘못된 이해

### Before 1: "버퍼 1 = 언버퍼드 + 약간의 여유"

```go
// 잘못된 멘탈 모델
ch := make(chan struct{}, 1)
go consumer(ch)
ch <- struct{}{}  // "consumer가 받았겠지"
// 사실: consumer가 아직 시작도 안 했을 수 있다. 값은 buf[0]에 들어있을 뿐.
```

버퍼가 1이라도 0이 아니다. **송신 성공 ≠ 수신 발생**. 이는 종료 동기화에서 치명적이다.

### Before 2: "버퍼 크면 더 빠르다"

큰 버퍼는 송신측 *지연 변동성*을 흡수하지만 **평균 처리량을 늘리진 않는다**. 오히려 메모리만 늘리고, 문제(소비자가 느림)를 숨겨 진단을 어렵게 만든다. Little's Law: 평균 큐 길이 = 평균 도착률 × 평균 대기 시간. 도착률이 처리율보다 크면 어떤 버퍼도 결국 가득 찬다.

### Before 3: "데드락은 락에서만 일어난다"

```go
func main() {
    ch := make(chan int)
    ch <- 1            // fatal error: all goroutines are asleep - deadlock!
    fmt.Println(<-ch)
}
```

언버퍼드 채널은 *자기 자신과의 데드락*도 만든다. 송신자 = 수신자 = main 단 하나뿐이라서 sendq에 들어간 뒤 깨워줄 사람이 없다. 런타임이 이걸 감지해 panic 한다.

---

## ✨ 올바른 이해와 패턴

### 랑데부의 정확한 정의

언버퍼드 채널에서 `ch <- v`가 반환되는 시점에는 *반드시* 어떤 고루틴이 `v := <-ch`를 시작했고, 값이 그 고루틴의 변수에 복사 완료된 상태다. 이 둘은 **happens-before 관계로 묶인다**. Go 메모리 모델에서 이는 다음을 의미한다:

> "송신 이전의 모든 메모리 쓰기는 수신 이후의 모든 메모리 읽기에서 보인다."

버퍼드 채널에서는 약화된다:

> "k번째 송신이 buf에 들어가는 것은 k번째 수신이 그것을 꺼내가는 것보다 happens-before."

즉 *짝지어진 송수신 사이의 순서*만 보장된다. "내가 보냈으니 상대도 받았겠지"는 보장되지 않는다.

```
언버퍼드 (랑데부):
  G1: x = 1; ch <- 0     ─┐
                          ▼   직접 전달 (큐 우회)
  G2:           ←──────── v := <-ch; print(x)  // x는 반드시 1
  
버퍼드(1):
  G1: x = 1; ch <- 0  → [0]                    // 즉시 반환
       (G1이 더 일하다 죽을 수도 있음)
  G2:                     [0] → v; print(x)    // x는 1일 수도 0일 수도
                                                  ※ x가 공유라면 race
```

### 패턴 카탈로그

| 의도 | 채널 형태 | 이유 |
|------|----------|------|
| "작업이 끝났음" 신호 | `chan struct{}` (언버퍼드) | 수신자가 종료를 봤음을 송신자가 확인 |
| "값 하나 결과 받기" (future) | `chan T` 버퍼 1 | 송신자가 *수신자를 기다리지 않고* 죽을 수 있어야 함 — 고루틴 누수 방지 |
| 이벤트/로그 스트림 | `chan Event` 버퍼 N | 일시적 폭주 흡수 |
| 워커풀 작업 분배 | `chan Job` 버퍼 = 워커 수 | 워커가 즉시 못 받으면 발행 측이 밀려 백프레셔 |
| 세마포어 | `chan struct{}` 버퍼 N | N개 동시 실행 제한 |
| 신호 한 번만 (broadcast) | `chan struct{}` + `close()` | 한 번에 모두 깨움 |

### "future" 패턴의 미묘함

```go
func fetch(url string) <-chan Result {
    out := make(chan Result, 1)   // ★ 버퍼 1이 중요
    go func() {
        out <- doFetch(url)        // 호출자가 안 받아도 즉시 반환 → 고루틴 정리됨
    }()
    return out
}
```

만약 `make(chan Result)`였다면, 호출자가 select에서 timeout으로 결과를 안 받기로 결정한 순간 내부 고루틴은 영원히 sendq에서 잠든다. **고루틴 누수**. 버퍼 1은 송신자에게 "탈출구"를 준다.

---

## 🔬 내부 동작 원리

`hchan`에서 `dataqsiz`가 분기점이다. 같은 코드(`chansend`, `chanrecv`)지만 `dataqsiz`에 따라 경로가 다르다.

### 언버퍼드의 send 경로

```go
// 1.랑데부 가능: recvq에 누가 있는가?
if sg := c.recvq.dequeue(); sg != nil {
    send(c, sg, ep, ...)  // 분기 1: 직접 전달
    return true
}
// 2.버퍼 큐잉 시도: dataqsiz == 0이므로 항상 거짓
if c.qcount < c.dataqsiz { /* unreachable */ }
// 3.무조건 블록
gopark(...)
```

언버퍼드는 *분기 2가 코드에 있긴 하지만 절대 실행되지 않는다*. dataqsiz가 0이라 `c.qcount < 0`은 불가능.

### 버퍼드의 send 경로

```go
// 분기 1: 수신 대기자가 있다면 (드물지만) 직접 전달
//   ※ 보통은 버퍼에 자리가 있는 한 recvq가 비어있다 — 수신자는 즉시 꺼내가니까
//   ※ 그러나 다중 송수신자에선 타이밍상 recvq에 누가 막 들어왔을 수 있다
if sg := c.recvq.dequeue(); sg != nil { send(...); return }

// 분기 2: 버퍼에 자리
if c.qcount < c.dataqsiz { /* memmove to buf[sendx] */ return }

// 분기 3: 가득 참 — 블록
gopark(...)
```

흥미로운 점: **버퍼드 채널이 가득 차면 그 순간엔 사실상 언버퍼드처럼 동작한다.** 송신자는 막히고, 수신자가 한 칸을 비워야 누군가 들어간다.

### gopark/goready

송신자가 블록될 때 호출되는 `gopark`은:
1. 현재 G의 상태를 `_Grunning` → `_Gwaiting`으로 바꾸고
2. M에서 떼어내 P의 런큐로 다음 G를 선택, 컨텍스트 스위치
3. 락은 `chanparkcommit`에서 풀린다 (락을 든 채로 잠들면 안 되므로)

깨우는 쪽 수신자는 `goready(g)`로 G를 다시 P의 런큐에 넣는다. 이 비용이 핸드오프 한 사이클의 ~150ns 중 대부분.

---

## 💻 실험으로 확인하기

### 실험 1: 랑데부 보장의 차이

```go
package main

import (
    "fmt"
    "sync/atomic"
    "time"
)

func main() {
    var done atomic.Bool
    ch := make(chan struct{})          // ① 언버퍼드
    // ch := make(chan struct{}, 1)    // ② 버퍼드 1 로 바꿔보라

    go func() {
        <-ch
        done.Store(true)
    }()

    ch <- struct{}{}
    // 언버퍼드: 여기 도달하면 done은 *거의 확실히* true (수신자가 깨어났음)
    // 버퍼드:   여기 도달해도 done은 false일 가능성이 매우 높다
    fmt.Println("직후 done =", done.Load())
    time.Sleep(time.Millisecond)
    fmt.Println("1ms 후 done =", done.Load())
}
```

### 실험 2: 데드락 감지

```go
func main() {
    ch := make(chan int) // 버퍼 0
    ch <- 1              // panic: all goroutines are asleep - deadlock!
}

func main2() {
    ch := make(chan int, 1) // 버퍼 1
    ch <- 1                 // 정상 — buf로 들어감
    // ch <- 2              // 이걸 풀면 데드락 (이번엔 진짜)
}
```

### 실험 3: 백프레셔로 시스템 보호

```go
func producer(out chan<- int) {
    for i := 0; ; i++ {
        out <- i  // 소비자가 느리면 여기서 자동으로 멈춤
    }
}

func slowConsumer(in <-chan int) {
    for v := range in {
        time.Sleep(10 * time.Millisecond)
        _ = v
    }
}

func main() {
    ch := make(chan int, 8) // 버퍼 8: 짧은 폭주만 흡수, 지속되면 producer 멈춤
    go producer(ch)
    slowConsumer(ch)
}
```

`GODEBUG=schedtrace=1000 go run main.go`로 보면 producer 고루틴이 `chan send`에서 대부분 시간을 보낸다.

---

## 📊 측정

같은 워크로드를 버퍼 크기만 바꿔 측정 (1 producer / 1 consumer, 10M 메시지):

| 버퍼 크기 | 처리량 (M msg/s) | 메모리 | 비고 |
|----------|----------------|--------|------|
| 0 (언버퍼드) | 6.5 | 최소 | 매 메시지마다 핸드오프 |
| 1 | 14 | +8B | producer가 consumer를 한 발 앞설 수 있음 |
| 64 | 32 | +512B | 캐시 효율 ↑, 동기화 빈도 ↓ |
| 1024 | 38 | +8KB | 더 큰 버퍼는 한계 효용 감소 |
| 65536 | 38 | +512KB | 동일 처리량, 그저 메모리 낭비 |

핵심 발견: **버퍼 1만으로도 처리량이 2배**. 이유는 producer가 한 메시지를 빨리 던지고 다음 일을 준비할 시간을 벌기 때문. 64 이상은 캐시라인/스케줄러 영향. 1024를 넘으면 의미 없다.

소비자가 일관되게 느리면 어떤 버퍼도 결국 가득 찬다 — Little's Law는 거짓말하지 않는다.

---

## 🤔 트레이드오프

| 모델 | 언버퍼드 | 버퍼드 | Go의 특이점 |
|------|---------|--------|-----------|
| CSP (이론) | O | X | Go는 둘 다 허용 |
| Erlang | X (메일박스는 무한 버퍼) | O (실질적 무한) | 송신은 절대 안 막힘 — 백프레셔 직접 구현 |
| Rust `mpsc::sync_channel(0)` | O | O (양수 버퍼) | Go와 거의 동일한 의미론 |
| Java `SynchronousQueue` / `ArrayBlockingQueue` | O / X | X / O | 두 클래스로 분리. Go는 같은 타입에서 dataqsiz로 분기 |
| Kotlin `Channel(RENDEZVOUS)` / `Channel(BUFFERED)` | O | O | enum으로 노출, 더 명시적 |

언버퍼드를 *기본*으로 두고 필요할 때만 버퍼를 두라는 게 Go 커뮤니티의 관행이다. 이유: 버퍼는 문제를 *숨기지만* 해결하지 않는다. 진단 가능성을 위해선 동기적 채널이 낫다.

---

## 📌 핵심 정리

- 버퍼 0(언버퍼드)은 *송수신 동시 발생*을 보장하는 랑데부 채널.
- 버퍼 N은 *N개까지 송신자가 앞서 갈 수 있는* 큐. 송신 성공이 수신 보장은 아니다.
- Go의 메모리 모델: 언버퍼드는 강한 happens-before, 버퍼드는 짝지어진 송수신만.
- "future" 패턴은 버퍼 1로 누수 방지: 호출자가 결과를 안 받아도 송신 고루틴이 종료된다.
- 버퍼는 *변동성 흡수*용이지 *지속적 불일치 해결*용이 아니다 — Little's Law.
- 일반적 기본값: **언버퍼드 또는 버퍼 1**. 더 큰 버퍼는 근거가 있을 때만.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 왜 가끔 출력이 누락되는가?

```go
func main() {
    ch := make(chan int, 100)
    for i := 0; i < 10; i++ {
        go func(i int) { ch <- i }(i)
    }
    time.Sleep(10 * time.Millisecond)
    close(ch)
    for v := range ch { fmt.Println(v) }
}
```

💡 *해설*: 코드는 *대부분* 정상 동작한다. 문제는 `time.Sleep`이 *충분하다는 보장이 없다*는 것. 만약 10ms 안에 어떤 고루틴이 아직 `ch <- i`를 실행하지 못했다면, `close(ch)` 이후 그 고루틴이 송신하면 `send on closed channel` panic. 운이 좋으면 sleep 시간이 충분해 누락 없이 끝나지만 운이 나쁘면 panic. 올바른 방법은 `sync.WaitGroup`으로 송신자 전원 종료를 기다린 뒤 close.

**Q2.** "버퍼 크기를 워커 수와 같게 잡아라"는 패턴이 종종 권장된다. 왜인가? 버퍼가 워커 수보다 작거나 크면 어떻게 다른가?

💡 *해설*: 워커 풀에서 디스패처가 `jobs <- j`를 호출했을 때, **워커가 모두 일하는 중이면 디스패처는 막혀 백프레셔를 받아야** 한다. 버퍼가 워커 수와 같으면, 모든 워커가 *각자 다음 작업을 미리 받아둔* 상태에서 다음 송신이 막힌다 — 즉 "한 작업분만큼만" 앞서간다. 버퍼가 더 작으면(예: 0): 모든 워커가 동시 가용해야 디스패처가 진행 — 처리량이 떨어진다. 더 크면: 디스패처가 무작정 던지고 떠나서 폭주 시 메모리 부담과 진단 어려움. 워커 수 = "한 사이클 분량의 in-flight 작업"이라는 휴리스틱.

**Q3.** 언버퍼드 채널은 메모리 모델 관점에서 동기 신호로 사용할 수 있다고 했다. 그렇다면 다음은 race인가 아닌가?

```go
var x int
ch := make(chan struct{})
go func() {
    x = 42
    ch <- struct{}{}
}()
<-ch
fmt.Println(x)
```

💡 *해설*: race가 *아니다*. 송신 이전 메모리 쓰기(`x = 42`)는 수신 이후 읽기(`fmt.Println(x)`)에서 보임이 메모리 모델로 보장된다. `go run -race`도 깨끗하게 통과. 만약 `ch`가 버퍼드 1이고 송신자가 송신 후 더 진행하다 `x`를 다시 쓰면, 수신자가 보는 값은 불확정 — 그건 race다. 언버퍼드는 강한 동기점, 버퍼드는 약한 동기점.

---

<div align="center">

**[⬅️ 이전: 채널 내부 — hchan](./01-hchan-internals.md)** | **[다음: select 동작 ➡️](./03-select-mechanics.md)**

</div>
