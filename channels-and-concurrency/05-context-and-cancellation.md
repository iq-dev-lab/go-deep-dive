# context와 취소 — 트리 구조의 종료 신호

> "context는 데이터를 나르는 가방이 아니다. *고루틴 트리의 종료 전파*를 위한 표준 채널이다."

---

## 🎯 핵심 질문

1. `context.Context`는 왜 인터페이스인가? 구조체가 아닌 이유는?
2. `WithCancel`이 반환하는 자식 컨텍스트는 부모와 어떻게 *연결*되는가?
3. 부모를 취소하면 자식들이 자동 취소되는 메커니즘은? 거꾸로 자식 취소는 부모에 영향이 있는가?
4. `WithValue`는 왜 "오용 위험" 평이 따르는가? 어떻게 써야 안전한가?
5. 함수 시그니처에 `ctx context.Context`를 *첫 번째 인자*로 두라는 관례의 이론적 근거는?

---

## 🔍 왜 이게 존재하는가

분산 시스템과 서버에서 한 요청이 *수십 개 고루틴 + 수십 개 RPC*로 펼쳐진다. 클라이언트 연결이 끊기거나 타임아웃이 발생하면 그 모든 작업을 *즉시 멈춰야 한다*. 안 그러면 자원 낭비 + 의미 없는 응답 생성.

이전 방식: 함수마다 `done chan struct{}`를 전달, 타임아웃마다 직접 timer 설정, 키-값을 전달하려면 별도 인자 — **함수 시그니처 폭발**.

Go 1.7에 도입된 `context.Context`는 이 모두를 **하나의 인터페이스**로 통합:

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}    // 취소 신호 채널
    Err() error               // 왜 취소됐는지
    Value(key any) any        // 키 기반 값
}
```

요구사항:

1. **트리 구조**: 한 요청이 만드는 모든 고루틴이 같은 루트에서 파생.
2. **전파**: 부모 취소 → 모든 자식 취소.
3. **데드라인 상속**: 자식은 부모보다 더 긴 데드라인을 가질 수 없다.
4. **합성 가능**: `WithCancel`, `WithTimeout`, `WithDeadline`, `WithValue`를 자유롭게 중첩.
5. **goroutine-safe**: 여러 고루틴이 동시에 Done() 채널을 listen.

---

## 😱 잘못된 이해

### Before 1: "ctx는 옵션이니까 안 받아도 된다"

```go
func DoWork() error {                   // ctx 없음
    resp, err := http.Get("...")         // 클라이언트가 끊겨도 못 멈춤
    ...
}
```

서버 코드에서 ctx 없는 함수는 *시한폭탄*이다. 호출자가 취소해도 이 함수는 끝까지 실행. 라이브러리를 만들 때 *외부 I/O나 장시간 연산이 있다면 항상 ctx를 받아야 한다*.

### Before 2: "ctx.Value로 다 보내면 편하다"

```go
ctx = context.WithValue(ctx, "userID", "abc")
ctx = context.WithValue(ctx, "db", db)
ctx = context.WithValue(ctx, "logger", logger)
// 함수 내부에서 ctx.Value("db").(*DB) 로 꺼내 씀
```

문제: (1) 타입 안전성 없음, (2) 호출자가 무엇을 넣었는지 함수 시그니처만 봐선 모름, (3) 키 충돌 위험, (4) "암묵적 의존성". 권장: ctx.Value는 *요청 범위 메타데이터*(trace ID, 인증 정보)에만. 비즈니스 의존성(db, logger)은 명시적 인자.

### Before 3: "취소만 받고 응답은 그대로"

```go
func work(ctx context.Context) Result {
    for { select {
        case <-ctx.Done(): return Result{} // 그냥 빈 결과
        case j := <-jobs: process(j)
    }}
}
```

호출자가 `ctx.Err()`로 *왜* 취소됐는지 알 수 있어야 한다. 빈 결과 + nil 에러는 정상 종료와 구분 안 됨. 관용구: 취소 시 `ctx.Err()`(Canceled 또는 DeadlineExceeded)를 그대로 반환.

---

## ✨ 올바른 이해와 패턴

### 트리 구조

```
ctx0 = context.Background()           ← 절대 취소되지 않음, 루트
 │
 ├─ ctx1 = WithCancel(ctx0)            cancel1()
 │   │
 │   ├─ ctx2 = WithTimeout(ctx1, 5s)   cancel2() 또는 5초 후 자동
 │   │   │
 │   │   └─ ctx3 = WithValue(ctx2, key, v)
 │   │
 │   └─ ctx4 = WithCancel(ctx1)        cancel4()
 │
 └─ ctx5 = WithDeadline(ctx0, t)       cancel5() 또는 t 시각 후 자동
```

규칙:
- 부모 취소 → 모든 후손 취소 (Done 채널이 close 전파)
- 자식 취소 → 부모는 *영향 없음*
- 자식의 데드라인이 부모보다 늦으면 *부모 데드라인*이 적용

### 함수 시그니처 관례

```go
// 항상 첫 인자, ctx로 명명, ctx.Context 타입
func Query(ctx context.Context, sql string, args ...any) (*Rows, error)
```

이유: (1) 어떤 함수가 취소 가능한지 IDE 자동완성과 grep으로 즉시 식별, (2) HTTP 핸들러 같은 시작점에서 받은 ctx를 단순 전달, (3) 일관성으로 코드 리뷰 부담 감소.

### 정형 패턴

**HTTP 핸들러**

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()              // 연결 끊기면 자동 취소
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()                  // ★ 반드시 호출 — 누수 방지
    res, err := db.QueryContext(ctx, "...")
    ...
}
```

**워커가 ctx 받기**

```go
func worker(ctx context.Context, jobs <-chan Job) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case j, ok := <-jobs:
            if !ok { return nil }
            if err := process(ctx, j); err != nil { return err }
        }
    }
}
```

**errgroup으로 첫 에러에 모두 취소**

```go
import "golang.org/x/sync/errgroup"

g, ctx := errgroup.WithContext(ctx)
for _, url := range urls {
    url := url
    g.Go(func() error { return fetch(ctx, url) })
}
if err := g.Wait(); err != nil { /* 한 명이라도 에러면 ctx 자동 cancel */ }
```

### cancel 호출은 *항상 defer*

```go
ctx, cancel := context.WithCancel(parent)
defer cancel()      // ★ 정상 종료 시에도 호출 — 부모의 자식 리스트에서 제거 안 하면 누수
```

`cancel()`은 두 가지 일을 한다: (1) Done 채널을 close, (2) 부모의 children map에서 자기를 제거. (2)를 안 하면 부모가 살아있는 동안 우리도 살아있다 — 메모리 누수.

---

## 🔬 내부 동작 원리

`context` 패키지의 핵심 구현(요약):

```go
// emptyCtx — Background()와 TODO()의 본체. 모든 메서드가 nil/false를 반환.
type emptyCtx int
func (*emptyCtx) Done() <-chan struct{} { return nil }   // nil 채널 → select에서 영영 안 깨움

// cancelCtx — 취소 가능한 컨텍스트
type cancelCtx struct {
    Context                          // 부모
    mu       sync.Mutex
    done     atomic.Value             // chan struct{}, 지연 생성
    children map[canceler]struct{}    // 자식들 (cancel 시 전파)
    err      error
}

func (c *cancelCtx) cancel(removeFromParent bool, err error) {
    c.mu.Lock()
    if c.err != nil { c.mu.Unlock(); return }  // 이미 취소됨
    c.err = err
    d, _ := c.done.Load().(chan struct{})
    if d == nil { c.done.Store(closedchan) } else { close(d) }
    for child := range c.children { child.cancel(false, err) }  // 재귀 전파
    c.children = nil
    c.mu.Unlock()
    if removeFromParent { removeChild(c.Context, c) }
}
```

핵심 포인트:

1. **Done 채널 지연 생성**: 아무도 `Done()`을 호출하지 않으면 채널을 안 만든다 — 메모리 절약.
2. **emptyCtx의 Done은 nil**: nil 채널 수신은 영원히 block → `select`에서 그 case는 영원히 비활성. Background 컨텍스트가 *절대 취소되지 않는* 의미론.
3. **`closedchan`**: 미리 닫혀있는 전역 채널 — 취소 직후 Done()을 부르면 이걸 반환.
4. **cancel 전파**: 자식들을 재귀적으로 cancel. 락 잡고 children map 순회.
5. **부모로부터 자기 제거**: 자식 cancel이 부모 children 맵에 남아있으면 누수.

### timerCtx (WithTimeout, WithDeadline)

```go
type timerCtx struct {
    cancelCtx
    timer    *time.Timer
    deadline time.Time
}

// WithDeadline 핵심
c := &timerCtx{cancelCtx: newCancelCtx(parent), deadline: d}
propagateCancel(parent, c)
dur := time.Until(d)
if dur <= 0 { c.cancel(true, DeadlineExceeded); return c, ... }
c.timer = time.AfterFunc(dur, func() {
    c.cancel(true, DeadlineExceeded)
})
```

cancel 시 `timer.Stop()` 호출 — 안 그러면 timer가 발화 후 cancel을 한 번 더 호출 (idempotent라 무해하지만 timer heap 부담).

### valueCtx

```go
type valueCtx struct {
    Context
    key, val any
}
func (c *valueCtx) Value(key any) any {
    if c.key == key { return c.val }
    return c.Context.Value(key)   // 부모로 위임 — 트리 위로 검색
}
```

Value 조회는 트리를 부모 방향으로 *선형 탐색*한다. 깊이 N이면 O(N). 그래서 ctx에 100개 값 넣고 자주 꺼내면 느림.

### propagateCancel

```go
// 부모 -> 자식 cancel 전파를 위한 등록
func propagateCancel(parent Context, child canceler) {
    done := parent.Done()
    if done == nil { return }       // 부모가 절대 취소 안 됨 (Background)
    select {
    case <-done:
        child.cancel(false, parent.Err())   // 부모 이미 취소됨 — 즉시 전파
        return
    default:
    }
    if p, ok := parentCancelCtx(parent); ok {
        // 부모도 cancelCtx면 children map에 직접 등록 (O(1) cancel)
        p.children[child] = struct{}{}
    } else {
        // 사용자 정의 Context면 goroutine으로 done 감시
        go func() {
            select {
            case <-parent.Done(): child.cancel(false, parent.Err())
            case <-child.Done():
            }
        }()
    }
}
```

후자(사용자 정의 Context를 부모로 둔 경우)는 *고루틴을 하나 띄운다*. 자주 그러면 누적되니, 표준 context 타입을 사용하는 게 효율적.

---

## 💻 실험으로 확인하기

### 실험 1: 취소 전파 시간

```go
package main

import (
    "context"
    "fmt"
    "time"
)

func main() {
    parent, cancel := context.WithCancel(context.Background())
    defer cancel()

    ch := make(chan time.Duration, 100)
    for i := 0; i < 100; i++ {
        ctx, _ := context.WithCancel(parent)
        go func() {
            start := time.Now()
            <-ctx.Done()
            ch <- time.Since(start)
        }()
    }
    time.Sleep(time.Millisecond)
    t := time.Now()
    cancel()
    for i := 0; i < 100; i++ {
        d := <-ch
        fmt.Printf("자식 %d 깨어남: 부모 cancel 이후 +%v\n", i, d-time.Since(t))
    }
}
```

대부분 마이크로초 단위로 깨어남 — close 한 번에 모두 깨우는 채널 메커니즘.

### 실험 2: cancel 안 부르면 누수

```go
func leak() {
    for i := 0; i < 1000; i++ {
        ctx, _ := context.WithTimeout(context.Background(), time.Hour)
        // cancel을 안 부른다 — timer가 1시간 후에야 정리됨
        _ = ctx
    }
}

func main() {
    leak()
    runtime.GC()
    time.Sleep(time.Second)
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    fmt.Println("HeapAlloc:", m.HeapAlloc)
    // timer 1000개가 timer heap에 남음
}
```

`go vet`에 `lostcancel` 검사기가 있어 컴파일 타임에 잡아준다.

### 실험 3: Value 깊이별 비용

```go
func makeDeep(n int) context.Context {
    ctx := context.Background()
    for i := 0; i < n; i++ {
        ctx = context.WithValue(ctx, i, i)
    }
    return ctx
}

func BenchmarkValue(b *testing.B) {
    ctx := makeDeep(100)
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = ctx.Value(0)   // 가장 안쪽 = 100 단계 위임
    }
}
```

깊이에 선형. 자주 호출되는 값은 함수 진입 시 한 번 꺼내 변수에 보관.

---

## 📊 측정

| 작업 | 시간 |
|------|------|
| `context.WithCancel` 생성 | ~50 ns |
| `context.WithTimeout` 생성 (timer 포함) | ~250 ns |
| `cancel()` 호출 (자식 0개) | ~30 ns |
| `cancel()` 호출 (자식 100개) | ~3 μs |
| `ctx.Done()` 호출 (단일) | ~5 ns |
| `ctx.Value` 깊이 1 | ~5 ns |
| `ctx.Value` 깊이 10 | ~30 ns |
| `ctx.Value` 깊이 100 (미스) | ~300 ns |

핵심 발견:
- WithTimeout이 WithCancel보다 5배 비쌈 — timer 할당과 timer heap 갱신 때문.
- 빈번한 작은 단위 작업마다 timeout context를 새로 만들면 GC 압력. 더 큰 단위에 한 번 걸기.
- ctx.Value는 *얕게* 쓰기.

---

## 🤔 트레이드오프

| 모델 | 표현 | Go context와의 차이 |
|------|------|-------------------|
| Java Future + cancel() | 객체에 cancel 메서드 | 트리 전파 없음. 명시적 연결 필요. |
| Rust Tokio `CancellationToken` | 트리 구조 토큰 | 거의 같은 의미. Rust는 컴파일러가 *cancel 누락*을 더 잘 잡음. |
| Kotlin `CoroutineScope` + Job 트리 | 구조적 동시성 | scope 끝나면 자동 cancel. Go보다 더 강제. |
| Erlang `link` / `monitor` | 프로세스 링크 | 한쪽 죽으면 신호 — 비슷한 트리 전파. |
| C# `CancellationToken` | 토큰 + Source | 거의 같은 의미. Go보다 인기 ↑. |

Go context의 **장점**: 표준 라이브러리 통합, 모든 stdlib I/O가 받음, 명시적이지만 가볍다.
**단점**: 함수 시그니처에 *반드시 들어가야* 하는 의식. 잊으면 누수. 컴파일러가 강제 못 함 (`go vet`만 도움).

---

## 📌 핵심 정리

- `Context`는 *트리 구조의 취소 신호 + 데드라인 + 키-값 저장소* 인터페이스.
- `Background()`/`TODO()`는 절대 취소되지 않는 루트. Done() 채널이 nil.
- `WithCancel/WithTimeout/WithDeadline`은 자식을 만들고 부모 children map에 등록.
- 부모 cancel은 *재귀로 모든 자식 cancel*. 자식 cancel은 부모 영향 없음.
- **cancel은 항상 `defer cancel()`** — 안 부르면 부모 children map과 timer heap에 누수.
- `WithValue`는 *요청 범위 메타데이터*만. 비즈니스 의존성은 명시적 인자.
- 함수 시그니처: `func F(ctx context.Context, ...) ...` — 첫 인자, `ctx` 명명.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 문제점을 찾아라.

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx, _ := context.WithTimeout(r.Context(), 5*time.Second)
    result, err := db.QueryContext(ctx, sql)
    ...
}
```

💡 *해설*: `cancel`을 받지 않아(`_`) 호출 안 함. 결과: (1) timer가 5초 다 흘러야 정리됨, (2) 부모 children map에 이 자식이 5초간 남음. 핸들러가 빈번하면 timer 누적. 또 `go vet`이 `lostcancel` 경고. 수정:

```go
ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
defer cancel()
```

`defer cancel()`은 *정상 종료 시*에도 호출되어 timer를 Stop하고 부모에서 자기를 제거.

**Q2.** 부모 ctx의 데드라인이 100ms 후이고, 자식을 `WithTimeout(parent, 1*time.Minute)`로 만들면 자식의 실제 데드라인은?

💡 *해설*: 100ms 후. `WithTimeout` 내부에서 `WithDeadline` 호출 시 *부모 데드라인이 더 가까우면* 그것을 채택. 의미상: 부모가 100ms 후 죽으면 자식도 무조건 죽는다 — 자식이 1분을 약속받았다 해도 부모가 안 살아있으면 무의미. 코드:

```go
if cur, ok := parent.Deadline(); ok && cur.Before(d) {
    return WithCancel(parent)   // 부모 데드라인이 더 가까우니 그냥 cancelCtx로
}
```

**Q3.** ctx.Value로 logger를 전달하는 것과 함수 인자로 전달하는 것의 트레이드오프는?

💡 *해설*: ctx 사용의 장점: 함수 시그니처가 짧음, 깊이 있는 호출 스택에 자동으로 흐름. 단점: (1) 함수가 logger를 쓴다는 사실이 시그니처에 안 나옴 — 모의 객체 주입 어려움, (2) 타입 안전성 손실(`any`), (3) 키 정의 위치 분산, (4) 동일 ctx로 다른 logger를 강제하기 위해 새 ctx 생성 필요. 인자 전달의 장점: 명시적, 타입 안전, 의존성 주입 친화. 단점: 시그니처 비대. 권장: *cross-cutting 메타데이터*(trace_id, request_id)는 ctx, *비즈니스 의존성*(logger, db)은 인자 또는 구조체 필드.

---

<div align="center">

**[⬅️ 이전: 동시성 패턴](./04-concurrency-patterns.md)** | **[다음: 동기화 프리미티브 ➡️](./06-sync-primitives.md)**

</div>
