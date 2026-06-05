# select 동작 — 여러 채널을 동시에 기다리기

> "select는 채널의 switch가 아니다. 런타임이 *공정한 추첨*과 *원자적 등록/취소*를 수행하는 미니 스케줄러다."

---

## 🎯 핵심 질문

1. select가 여러 case 중 하나만 골라야 할 때, "어떻게" 고르는가? FIFO인가, 작성 순서인가?
2. `default`가 있는 select와 없는 select는 런타임 경로가 어떻게 다른가?
3. select가 잠들 때, *모든 case 채널*의 대기열에 자신을 등록해야 한다. 그럼 한 채널이 깨우면 나머지에서는 어떻게 자신을 빼는가?
4. 왜 nil 채널 case는 "이 case 비활성화" 관용구가 되는가?
5. select는 채널 연산 N개에 대해 O(N) 락을 잡는다. 어떻게 데드락 없이 그렇게 하는가?

---

## 🔍 왜 이게 존재하는가

채널 한 개만 보고 있을 수 있다면 세상은 단순하다. 그러나 현실은:

- 입력 채널 + 취소 채널 둘 다 듣기
- 결과 채널 + 타임아웃 채널 둘 다 듣기
- 여러 producer로부터 fan-in
- 백프레셔 있는 채널에 *논블로킹* 송신 시도

`select`는 이를 위한 *원자적 다중 대기*다.

```go
select {
case v := <-input:    handle(v)
case <-ctx.Done():    return ctx.Err()
case out <- result:   /* 송신 성공 */
case <-time.After(d): return ErrTimeout
default:              /* 아무것도 준비 안 됐을 때 */
}
```

요구사항:

1. **동시 준비 시 무작위 선택** — 공정성. 한 채널만 편애하면 starvation.
2. **default fast path** — 아무도 준비 안 됐을 때 즉시 빠져나갈 수 있어야 한다 (논블로킹).
3. **원자적 등록/취소** — 한 case가 깨우면 나머지에서 자기를 제거. 두 case가 동시에 발생하지 않게.
4. **데드락 회피** — N개 채널 락을 잡을 때 *순서*가 일관돼야 한다.

---

## 😱 잘못된 이해

### Before 1: "select는 위에서부터 순서대로 확인한다"

```go
select {
case <-fast:  // "이게 먼저 검사되니까 우선순위 높을 거야"
case <-slow:
}
```

거짓. 코드 작성 순서는 의미 없다. 런타임은 케이스들을 *무작위로 섞고* 검사한다. 두 채널이 동시에 준비됐을 때 어느 쪽이 선택될지는 확률 50/50.

우선순위를 두려면 명시적으로:

```go
// 1차: fast 검사
select {
case v := <-fast: handle(v); return
default:
}
// 2차: 둘 다 대기
select {
case v := <-fast: handle(v)
case v := <-slow: handle(v)
}
```

### Before 2: "default는 select의 else다"

C/Java의 switch default와 다르다. select의 default는 **"준비된 case가 하나도 없으면 즉시 실행"**이다. 즉 select 전체를 *논블로킹*으로 만든다. 잘못 쓰면 바쁜 루프(busy loop)가 된다:

```go
for {
    select {
    case v := <-ch: handle(v)
    default:         // ch가 비면 즉시 여기로 와서 CPU 태움
    }
}
```

### Before 3: "select는 가벼우니까 마음껏 써도 된다"

select 진입은 단순한 채널 연산보다 비싸다. 모든 case 채널의 락을 순서대로 잡아야 하고, sudog를 N개 할당해 모든 채널의 대기열에 넣어야 한다. case가 10개면 락 잡고 풀고 10번, sudog 10개. 특히 *high-frequency 핫패스*에선 단일 채널 연산으로 줄일 수 있는지 검토할 가치가 있다.

---

## ✨ 올바른 이해와 패턴

### selectgo의 핵심 알고리즘 (5단계)

```
선언된 case들  c1, c2, c3, c4, default

1. 무작위 셔플:    순회 순서 = [c3, c1, c4, c2]
2. 모든 락 잡기:    채널 포인터 주소 순으로 정렬해 데드락 없이 잠금
3. 1차 폴링:       순회 순서대로 "이 case가 지금 즉시 가능한가?" 검사
                  └─ 가능한 case 발견 → 그 동작을 수행하고 모든 락 풀고 반환
                  └─ default가 있으면 default 실행하고 반환
4. 등록(park):     모든 채널의 대기열에 sudog 추가, 락 풀고 잠듦
5. 깨어남:         한 채널에서 깨어나면 나머지 채널의 대기열에서 자신을 제거
                  └─ 그 case의 동작 수행
```

### 다이어그램

```
   case 0      case 1      case 2
  ┌──────┐    ┌──────┐    ┌──────┐
  │ chA  │    │ chB  │    │ chC  │
  └──────┘    └──────┘    └──────┘
      │           │           │
      ▼           ▼           ▼
     셔플 → [2, 0, 1] (이번 라운드 순회 순서)
                  │
                  ▼
     ┌─────────────────────────┐
     │ for i in 셔플:           │
     │   if 즉시가능(cases[i]):  │
     │     수행하고 반환         │
     │ if default: 실행, 반환    │
     └─────────────────────────┘
                  │ (아무도 준비 안 됨, default 없음)
                  ▼
     모든 채널에 sudog 등록:
        chA.recvq ← [..., me]
        chB.recvq ← [..., me]
        chC.sendq ← [..., me]
     gopark()
                  │
              (잠) ▼
        chB에서 누가 보냄 → goready(me)
                  │
                  ▼
     깨어나서 chA, chC에서 me 제거
     case 1의 동작 수행
```

### 흔한 패턴

**타임아웃**

```go
select {
case v := <-work:
    return v, nil
case <-time.After(time.Second):
    return zero, ErrTimeout
}
```

`time.After`는 내부적으로 1버퍼 채널을 만들고 timer가 발화하면 값을 넣는다. 주의: 타임아웃이 자주 발생하면 매번 채널+timer를 새로 만든다. 핫패스에선 `time.NewTimer`를 재사용하라.

**취소 + 작업**

```go
for {
    select {
    case <-ctx.Done():
        return ctx.Err()
    case job := <-jobs:
        process(job)
    }
}
```

**논블로킹 송신/수신**

```go
select {
case ch <- v:    // 받아주면 보낸다
default:         // 못 받으면 버린다 (drop)
}
```

**nil 채널로 case 비활성화**

```go
var out chan<- Result // 처음엔 nil
select {
case v := <-input: out = realOut; pending = compute(v)
case out <- pending: out = nil  // 보낸 뒤 다시 비활성화
}
```

nil 채널 case는 `gopark(...nilChan)`이라 *영원히 잠들기만 함*. 결과적으로 그 case는 절대 선택되지 않는다 — 동적으로 case를 켜고 끄는 트릭.

---

## 🔬 내부 동작 원리

`runtime/select.go`의 `selectgo`가 핵심. 컴파일러는 select 문을 다음 호출로 변환한다:

```go
// 의사 코드
order := generate_shuffle(ncases)
chosen, recvOK := selectgo(scases, order, ncases, blockable)
switch chosen {
case 0: /* case 0 본문 */
case 1: /* case 1 본문 */
...
}
```

`scases`는 각 case의 채널 포인터, 송수신 방향, element 포인터를 담은 배열.

### selectgo의 데드락 회피: 락 정렬

```go
// runtime/select.go (요약)
// pollorder: 폴링용 무작위 순서
// lockorder: 락을 잡을 때 사용할 정렬된 순서 (채널 주소 기준)

// 모든 채널의 락을 잡는다 — 정렬된 순서로
for _, casei := range lockorder {
    c := scases[casei].c
    if c != prev {
        lock(&c.lock)
        prev = c
    }
}
```

**왜 정렬?** 두 select가 동시에 같은 두 채널 {A, B}를 다른 순서로 잠그려 하면 데드락. 모두가 *주소 오름차순*으로 잡으면 사이클이 안 생긴다. 이건 운영체제 강의의 "리소스 정렬 락킹"의 교과서적 구현.

### 1차 폴링과 default

```go
// 무작위 폴링 순서로 검사
for _, casei := range pollorder {
    cas := &scases[casei]
    c := cas.c
    if cas.kind == caseRecv {
        if sg := c.sendq.dequeue(); sg != nil {
            recv(c, sg, cas.elem, ...)
            goto retc  // 모든 락 풀고 반환
        }
        if c.qcount > 0 { /* 버퍼에서 받기 */ goto bufrecv }
        if c.closed != 0 { goto rclose }
    }
    // ... send, default 도 비슷
}

if dfl != nil {
    // 모든 락 풀고 default 실행
    selunlock(scases, lockorder)
    casi = dfli; goto retc
}
```

### 등록과 park

준비된 게 없고 default도 없으면:

```go
// 자신을 모든 채널 대기열에 등록
gp := getg()
for _, casei := range lockorder {
    c := scases[casei].c
    sg := acquireSudog()
    sg.g = gp
    sg.isSelect = true  // ★ 중요
    sg.c = c
    if cas.kind == caseRecv {
        c.recvq.enqueue(sg)
    } else {
        c.sendq.enqueue(sg)
    }
}

// gopark — selparkcommit이 모든 락을 푼다
gopark(selparkcommit, nil, waitReasonSelect, ...)
```

`isSelect=true`인 sudog는 다른 채널 연산에서 깨울 때 **CAS로 winner 결정**한다. 두 채널이 거의 동시에 우리를 깨우려 하면 한쪽만 성공 — 이게 "case가 정확히 하나만 선택됨"을 보장하는 핵심.

### 깨어난 뒤 정리

```go
// 깨어났다 — 어느 case가 우리를 깨웠는지 sg에서 확인
for _, casei := range lockorder {
    c := scases[casei].c
    sg := /* 이 채널에 등록된 우리 sudog */
    if sg == winner {
        casi = casei
        // 깨운 측이 이미 데이터를 넣어/꺼내 두었다
    } else {
        // 다른 채널의 대기열에서 우리 sudog 제거
        c.recvq.dequeueSudoG(sg)
        releaseSudog(sg)
    }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 무작위 선택 검증

```go
package main

import "fmt"

func main() {
    counts := [2]int{}
    for i := 0; i < 100000; i++ {
        a := make(chan int, 1)
        b := make(chan int, 1)
        a <- 1; b <- 1   // 둘 다 즉시 가능
        select {
        case <-a: counts[0]++
        case <-b: counts[1]++
        }
    }
    fmt.Println(counts) // 약 [50000, 50000]
}
```

작성 순서대로면 항상 [100000, 0]이어야 하지만 결과는 거의 균등.

### 실험 2: nil 채널로 case 끄기

```go
func merge(a, b <-chan int, out chan<- int) {
    for a != nil || b != nil {
        select {
        case v, ok := <-a:
            if !ok { a = nil; continue }   // a가 닫히면 그 case 비활성화
            out <- v
        case v, ok := <-b:
            if !ok { b = nil; continue }
            out <- v
        }
    }
    close(out)
}
```

이 패턴은 fan-in에서 닫힌 채널이 계속 선택돼(닫힌 채널은 항상 즉시 *수신 가능*) busy loop가 되는 문제를 해결한다.

### 실험 3: 락 비용 측정

```go
func BenchmarkSelect1(b *testing.B) {
    ch := make(chan int, 1)
    for i := 0; i < b.N; i++ {
        select {
        case ch <- i:
        default:
        }
        <-ch
    }
}

func BenchmarkSelect4(b *testing.B) {
    chs := [4]chan int{}
    for i := range chs { chs[i] = make(chan int, 1) }
    for i := 0; i < b.N; i++ {
        select {
        case chs[0] <- i:
        case chs[1] <- i:
        case chs[2] <- i:
        case chs[3] <- i:
        }
        <-chs[i%4]
    }
}
```

case 수에 따라 폴링/락 잡기/sudog 처리 비용이 선형 증가.

---

## 📊 측정

| 시나리오 | 시간/op |
|---------|--------|
| 단일 채널 송수신 | ~30 ns |
| `select { case ch <- v: default }` (default fast path) | ~50 ns |
| select 2 case (블로킹) | ~250 ns |
| select 4 case (블로킹) | ~450 ns |
| select 8 case (블로킹) | ~900 ns |
| `time.After` 포함 select (블록 안 됨) | ~250 ns + timer 할당(~100 ns) |

핵심 비용:
1. 정렬된 락 N번 (잡고/풀고)
2. sudog N개 할당/반환
3. 무작위 셔플 비용

`time.After`는 매번 timer + 1버퍼 채널을 할당하므로 핫패스에선 GC 압력. 대안: `timer := time.NewTimer(d); defer timer.Stop()`을 select 밖에서 만들고 case `<-timer.C`로 쓴다.

---

## 🤔 트레이드오프

| 언어 | 다중 채널 대기 메커니즘 | Go select와 비교 |
|------|--------------------|-----------------|
| Rust | `tokio::select!`, `futures::select!` | 매크로 기반. polling 모델(future). 거의 같은 의미. |
| Erlang | `receive` + pattern match on mailbox | 채널이 하나(메일박스). 메시지 *내용*으로 분기. |
| C# | `Task.WhenAny` | future 기반. 채널 추상이 아니라 task. |
| Java | `Selector` (NIO) | 네트워크 fd 전용. 일반 동기화엔 부적합. |
| Kotlin | `select { onReceive(...) }` | suspend로 컴파일러가 변환. 의미는 동일. |
| C (epoll) | fd 다중 대기 | 너무 저수준. 채널 추상 없음. |

Go select의 *고유한 강점*: **모든 case에 등록 + winner CAS**라는 단순하고 결정적인 알고리즘. 약점: case 수에 선형 비용, 동적 case(런타임 결정)는 `reflect.Select`로만 가능하고 훨씬 느림.

---

## 📌 핵심 정리

- select는 *무작위로 셔플된 순서*로 case를 폴링하고, 즉시 가능한 게 있으면 그것을 실행.
- `default`는 "다 안 되면 즉시 빠짐" — 논블로킹 만들기.
- 잠들 때는 *모든 case 채널의 대기열에 sudog 등록*, 깨어나면 winner를 제외한 나머지에서 자기 제거.
- 락 잡기 순서는 *채널 주소 정렬*로 데드락 회피.
- nil 채널 case는 영구 비활성화 — 동적 case on/off 트릭.
- 비용은 case 수에 선형. `time.After`는 매번 할당 — 핫패스에선 Timer 재사용.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 정상 동작하는가? 동작한다면 어떤 case가 선택되는가?

```go
ch := make(chan int)
close(ch)
select {
case v := <-ch:    fmt.Println("recv:", v)
case ch <- 1:      fmt.Println("send")
}
```

💡 *해설*: 수신 case가 *즉시 가능*하다 — 닫힌 채널 수신은 제로값 반환. 송신 case는 panic을 일으킬 것이다(닫힌 채널 송신). select는 폴링 시 수신 case가 즉시 가능함을 발견하고 그쪽을 선택, `recv: 0`을 출력. 송신 case는 평가되지 않는다. 만약 채널이 *안 닫혔고 버퍼가 가득*이라 송신이 즉시 불가능하다면 select는 둘 다 잠들 case로 등록한다. 일반적으로 *닫힌 채널은 항상 수신 가능*해서 fan-in에서 골치 — nil로 끄는 게 정석.

**Q2.** 100개의 case가 있는 select는 한 번 진입할 때 락을 얼마나 잡는가? 데드락 없이 가능한 이유는?

💡 *해설*: case마다 채널이 다를 수 있으므로 최대 100개 락(중복 채널이 있으면 그만큼 덜). 정렬된 순서로 잡기 때문에 두 select가 동시에 겹치는 채널 집합을 잠그더라도 **같은 순서로 잠근다 → 사이클 없음 → 데드락 없음**. 이는 "자원 정렬 락킹(resource ordering)"이라는 고전적 데드락 회피 기법. 비용: 100개 락 잡기 × 두 번(잡고/풀기), 100개 sudog 할당/반환 — 무겁다. 동적으로 case가 많으면 `reflect.Select` 또는 *분할 select(두 단계로 나눠 처리)*를 고려.

**Q3.** "select에 `time.After`를 쓰면 메모리 누수가 생긴다"는 말을 들었다. 사실인가? 어떤 경우인가?

💡 *해설*: 부분적으로 사실. `time.After(d)`는 timer를 만들고 그 채널을 반환한다. select가 *다른* case로 선택되어 빠져나가도 timer는 `d` 시간 후 발화할 때까지 *런타임 timer heap에 남아있다*. 즉시 누수는 아니지만, 짧은 `d`로 자주 select를 돌리면 timer heap이 부풀어 GC와 timer 관리 비용이 증가. Go 1.23부터 일부 완화되었지만 핵심 권장은 여전: 핫패스에서는 `timer := time.NewTimer(d)`로 만들고 case `<-timer.C` 사용, 다른 case로 빠질 때 `if !timer.Stop() { <-timer.C }`로 정리.

---

<div align="center">

**[⬅️ 이전: 버퍼드 vs 언버퍼드](./02-buffered-vs-unbuffered.md)** | **[다음: 동시성 패턴 ➡️](./04-concurrency-patterns.md)**

</div>
