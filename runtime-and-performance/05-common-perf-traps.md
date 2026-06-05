# 흔한 성능 함정 — 박싱, 누수, defer, 그리고 string ↔ []byte

## 🎯 핵심 질문

1. 인터페이스 박싱은 정확히 *언제* 일어나며 어떻게 회피하는가?
2. 슬라이스 재할당과 grow 곡선(2x → 1.25x 전환점)은 어떻게 동작하는가?
3. 고루틴 누수는 어떻게 *측정*하고 *수정*하는가?
4. Go 1.14의 open-coded defer가 바꾼 것은? 1.20+ inlined defer는?
5. `string ↔ []byte` 변환은 왜 비싸고, 어떻게 unsafe 없이 줄이는가?

---

## 🔍 왜 이게 존재하는가

성능 문제의 80%는 알고리즘이 아니라 *반복되는 사소한 패턴*에서 나온다. JSON 인코딩, 로그 출력, 캐시 lookup, HTTP 핸들러. 각 패턴이 한 번에 50ns만 더 써도 RPS 10000에서 초당 500us, 분당 30ms를 잃는다. 이 문서는 Go 코드베이스에서 반복적으로 만나는 함정 다섯 가지를 정리한다.

```go
// 무해해 보이는 핸들러
func handle(w http.ResponseWriter, r *http.Request) {
    log.Printf("request: %s %s", r.Method, r.URL.Path) // 3 alloc
    user, _ := decodeUser(r.Body)                       // 5 alloc
    result := fmt.Sprintf("hello %s", user.Name)        // 2 alloc
    w.Write([]byte(result))                             // 1 alloc
}
```

핸들러 하나에 11번 할당. RPS 5000 → 초당 55000 할당 → GC가 100ms마다 깨어남.

---

## 함정 1: 인터페이스 박싱

### 잘못된 패턴

```go
// fmt.Sprintf의 ...any 박싱
msg := fmt.Sprintf("user=%d name=%s", id, name)
// id (int) → any로 박싱 (alloc)
// name (string)은 이미 reference type이지만 박싱 시 1 alloc

// log.Printf도 동일
log.Printf("status=%d", code) // code가 박싱

// any를 받는 함수
func cache(key string, value any) { ... }
cache("k", 42) // 42 박싱
```

### 올바른 패턴

```go
// strconv로 직접 buffer 작업
buf := make([]byte, 0, 64)
buf = append(buf, "user="...)
buf = strconv.AppendInt(buf, int64(id), 10)
buf = append(buf, " name="...)
buf = append(buf, name...)
msg := string(buf) // 마지막에 한 번만 alloc

// 또는 구조화된 로깅 (log/slog, zap, zerolog)
slog.Info("request", "id", id, "name", name)
// slog는 typed args를 받아 박싱 없이 처리
```

### 측정

```text
BenchmarkSprintf-10        5000000   245 ns/op   48 B/op   2 allocs/op
BenchmarkStrconvAppend-10 30000000    38 ns/op   24 B/op   1 allocs/op
BenchmarkSlog-10           8000000   142 ns/op    0 B/op   0 allocs/op
```

slog의 typed args는 박싱을 피한다.

### 박싱이 일어나는 모든 곳

- `fmt.*` (`...any`)
- `log.*` (내부적으로 fmt 사용)
- `interface{}` 또는 `any`로 받는 어떤 함수든
- 슬라이스/맵/채널의 element type이 `any`
- type assertion이 빈 인터페이스에서 일어날 때 (반대 방향이지만 비용 있음)

---

## 함정 2: 슬라이스 재할당과 grow 곡선

### 잘못된 패턴

```go
// capacity 미지정 → 0, 1, 2, 4, 8, ... 으로 반복 재할당
var result []int
for _, x := range src {
    if filter(x) {
        result = append(result, x)
    }
}
```

`len(src) = 10000`이면 약 14번 재할당 + 데이터 복사.

### Grow 곡선 (Go 1.18+)

`runtime/slice.go`의 `growslice`:

```text
newcap = oldcap
if oldcap < 256:
    newcap = oldcap * 2
else:
    // gradual transition from 2x to 1.25x
    for newcap < required:
        newcap += (newcap + 3*256) / 4
```

256까지는 2배, 그 이후엔 점차 1.25배로 수렴. 이전(1.17까지)에는 1024 기준이었다. 변경 이유: 큰 슬라이스에서 메모리 낭비 감소.

### 올바른 패턴

```go
// 1. 정확한 크기 알 때
result := make([]int, 0, len(src))

// 2. 추정치라도 미리 잡기
result := make([]int, 0, len(src)/2) // 절반쯤 통과 예상

// 3. in-place filter
n := 0
for _, x := range src {
    if filter(x) { src[n] = x; n++ }
}
src = src[:n]
```

### 측정 (n=10000)

```text
BenchmarkNoCap-10        50000   28500 ns/op   357632 B/op   19 allocs/op
BenchmarkCap-10         200000    6120 ns/op    81920 B/op    1 allocs/op
BenchmarkInPlace-10     500000    2840 ns/op        0 B/op    0 allocs/op
```

In-place는 alloc 없이 완전 제거.

---

## 함정 3: 고루틴 누수

### 가장 흔한 누수 패턴

```go
// 패턴 A: 채널 receive에 deadlock
func leakyFetch(url string) <-chan Result {
    ch := make(chan Result) // unbuffered
    go func() {
        r := doFetch(url)
        ch <- r // ← receiver가 사라지면 영원히 block
    }()
    return ch
}

// 호출자
result := <-leakyFetch(url)
// timeout으로 호출자가 떠나면 goroutine 영원히 살아남음
```

```go
// 패턴 B: context 무시
func worker() {
    for {
        msg := <-incoming
        process(msg)
        // ctx.Done() 체크 없음 → 종료 신호 못 받음
    }
}

// 패턴 C: range over channel without close
func consumer(ch <-chan int) {
    for v := range ch { // sender가 close 안 하면 hang
        use(v)
    }
}
```

### 올바른 패턴

```go
// A 수정: buffered + select
func fetch(ctx context.Context, url string) <-chan Result {
    ch := make(chan Result, 1) // buffered → sender block 안 함
    go func() {
        r := doFetch(url)
        select {
        case ch <- r:
        case <-ctx.Done():
        }
    }()
    return ch
}

// B 수정: ctx.Done() select
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        case msg := <-incoming:
            process(msg)
        }
    }
}
```

### 측정 방법

```go
// 테스트에서 누수 검출
func TestNoLeak(t *testing.T) {
    before := runtime.NumGoroutine()
    doWork()
    runtime.GC()
    time.Sleep(10 * time.Millisecond) // GC가 끝난 후 정리 대기
    after := runtime.NumGoroutine()
    if after > before {
        t.Errorf("goroutine leak: %d → %d", before, after)
    }
}

// 또는 go.uber.org/goleak 패키지
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m)
}
```

프로덕션 모니터링:

```bash
# 시점 1
curl -s localhost:6060/debug/pprof/goroutine?debug=1 > g1.txt
# 시점 2 (30분 후)
curl -s localhost:6060/debug/pprof/goroutine?debug=1 > g2.txt
diff g1.txt g2.txt | grep "^>"
```

`runtime.NumGoroutine()`을 Prometheus에 export해서 상승 trend를 알람.

---

## 함정 4: defer 비용 변화

### Go 1.13 이전

매 defer가 `runtime.deferproc`로 heap에 defer record를 만들고, return 시 `runtime.deferreturn`이 unwind. 약 **35~50ns** 오버헤드 + 인라인 불가.

### Go 1.14: Open-coded defer

조건을 만족하면 컴파일러가 defer를 *매크로처럼* 펼친다:

- defer 개수 ≤ 8
- 함수가 루프 안에서 defer를 호출하지 않음
- 함수 본문이 너무 크지 않음

오버헤드 약 **1~2ns**.

### Go 1.20+: 더 적극적인 inline

defer 비용이 일반 함수 호출 수준으로 떨어짐. 단, panic recovery path는 여전히 expensive.

### 패턴

```go
// Bad: 루프 안 defer → 함수 종료 전 누적
func processAll(files []string) error {
    for _, name := range files {
        f, err := os.Open(name)
        if err != nil { return err }
        defer f.Close() // ← 모든 파일이 함수 끝날 때까지 열린 채
        process(f)
    }
    return nil
}

// Good: 별도 함수로 분리
func processAll(files []string) error {
    for _, name := range files {
        if err := processOne(name); err != nil { return err }
    }
    return nil
}

func processOne(name string) error {
    f, err := os.Open(name)
    if err != nil { return err }
    defer f.Close() // open-coded
    return process(f)
}
```

### 측정 (1.20 기준)

```text
BenchmarkNoDefer-10        2000000000   0.62 ns/op
BenchmarkOpenCodedDefer-10 1000000000   1.85 ns/op
BenchmarkHeapDefer-10        30000000  42.1  ns/op  ← 루프 안 또는 8개 초과
```

루프 안 defer는 20배 비싸진다.

---

## 함정 5: string ↔ []byte 변환

### 왜 비싼가

string은 immutable, []byte는 mutable. 안전한 변환은 데이터를 *복사*해야 한다.

```go
s := string(b)  // 새 메모리 할당 + 복사
b := []byte(s)  // 새 메모리 할당 + 복사
```

`len(s) = 4KB`면 매 변환마다 4KB alloc + memcpy.

### 컴파일러 최적화

Go 컴파일러는 *특정 패턴*에서 변환을 elide한다:

```go
// 1. map lookup
m := map[string]int{}
b := []byte("key")
v := m[string(b)] // ← 변환 안 일어남 (Go 1.5+)

// 2. comparison
if string(b) == "foo" { ... } // ← 변환 안 일어남

// 3. range
for i, c := range string(b) { ... } // ← 변환 안 일어남
```

이런 경우엔 그냥 써도 된다.

### 일반적인 회피 패턴

```go
// Bad: 매 요청마다 변환
func handle(body []byte) {
    s := string(body)
    if strings.Contains(s, "error") { ... }
}

// Good: bytes 패키지 사용
func handle(body []byte) {
    if bytes.Contains(body, []byte("error")) { ... }
    // 또는
    if bytes.Contains(body, errMarker) { ... } // 전역 상수
}
```

### unsafe 변환 (최후 수단, Go 1.20+)

```go
// Go 1.20+
import "unsafe"

// string → []byte (zero-copy, but READ-ONLY)
func unsafeBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

// []byte → string (zero-copy)
func unsafeString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b))
}
```

**경고:** 변환된 슬라이스를 수정하면 string의 immutability 가정이 깨져 race나 corruption 발생. 정말 핫패스에서, 변환 후 read-only로만 쓸 때만.

### 측정 (1KB 데이터)

```text
BenchmarkSafeConv-10         2000000   620 ns/op   1024 B/op   1 allocs/op
BenchmarkUnsafeConv-10    1000000000   0.31 ns/op     0 B/op   0 allocs/op
BenchmarkMapLookupString-10 50000000    24 ns/op       0 B/op   0 allocs/op
```

map lookup은 컴파일러 최적화로 이미 zero-alloc.

---

## 🔬 내부 동작 원리

### 박싱의 실제 (runtime/iface.go)

```text
interface{}는 두 워드:
  type ptr | data ptr

작은 값 (≤ pointer 크기):
  - bool, int, *T 같은 single-word는 data field에 직접 저장
  - 단, 항상 그런 건 아니고 컴파일러 결정에 따라 mallocgc 호출

큰 값 또는 GC-tracked:
  - mallocgc로 새 객체 → data가 포인터
```

`convT64`, `convTstring`, `convTslice` 등 runtime 함수가 박싱을 수행. assembly에서 `CALL runtime.convT64`를 보면 정수 박싱이다.

### 슬라이스 grow 알고리즘 변경 이력

- Go 1.0~1.17: oldcap < 1024면 2x, else 1.25x
- Go 1.18~: oldcap < 256이면 2x, 이후 점진적 transition
- 변경 이유: 1.18부터 generic 도입으로 작은 element type 슬라이스가 많아지며 메모리 fragmentation 우려 → 더 일찍 1.25x로 전환

### Open-coded defer 메커니즘 (Go 1.14)

함수 본문에 `bitmask`를 두어 어떤 defer가 *실제* 실행돼야 하는지 표시. return 직전에 bitmask를 보고 inline으로 cleanup 코드 실행. heap 할당, deferproc/deferreturn 호출 모두 제거.

panic이 일어나면 stack unwinder가 frame의 PC 위치에서 어떤 deferred 함수가 *실행 예정*이었는지 metadata를 읽어 처리.

---

## 💻 실험으로 확인하기

```bash
# 박싱 확인
go build -gcflags='-m' 2>&1 | grep "escapes to heap"

# 슬라이스 grow 추적
go build -gcflags='-d=ssa/check_bce/debug=1'

# defer 종류 확인 (어셈블리에 deferproc가 보이면 heap defer)
go tool compile -S file.go | grep deferproc

# goroutine 누수
go test -run=TestX -count=1 -race
```

### 누수 시뮬레이션

```go
func TestLeakDetect(t *testing.T) {
    n0 := runtime.NumGoroutine()
    for i := 0; i < 100; i++ {
        _ = leakyFetch("x") // 채널 받지 않음
    }
    runtime.GC()
    time.Sleep(50 * time.Millisecond)
    n1 := runtime.NumGoroutine()
    t.Logf("before=%d after=%d leaked=%d", n0, n1, n1-n0)
}
```

출력:
```text
before=2 after=102 leaked=100
```

100개 누수 확인.

---

## 📊 측정 — 함정별 임팩트 요약

| 함정 | Bad ns/op | Good ns/op | Bad alloc/op | Good alloc/op |
|------|----------|-----------|--------------|---------------|
| 인터페이스 박싱 | 245 | 38 | 2 | 1 |
| 슬라이스 미할당 | 28500 | 6120 | 19 | 1 |
| Heap defer (8개 초과) | 42 | 1.85 | 0 | 0 |
| string↔[]byte | 620 | 0.31 | 1 | 0 |
| 인터페이스 dispatch | 4.2 | 1.1 | 0 | 0 |

핫패스 한 곳에서 위 함정 두세 개가 겹치면 라이브 트래픽 처리량이 2~3배 차이난다.

---

## 🤔 트레이드오프

### 박싱 vs generic vs interface

| 접근 | 성능 | 코드 양 | 가독성 |
|------|------|--------|--------|
| `any` (박싱) | 느림 | 적음 | 좋음 |
| generic type param | 빠름 | 중간 | 중간 |
| 타입별 함수 복제 | 가장 빠름 | 많음 | 나쁨 |

Go 1.18+ generic은 박싱을 피하면서 코드 양을 절약. 단 generic은 GC shape 단위로 instantiation돼서 *모든* 타입이 각자 코드를 갖는 건 아님 (shared instantiation).

### unsafe 변환 vs 안전 변환

- 변환 결과를 외부 API에 넘기면 unsafe 금지 (수정될 수 있음)
- 내부 read-only 비교/lookup이면 unsafe 정당화 가능
- 가능하면 `bytes`/`strings` 패키지로 변환을 피하는 게 우선

### 다른 언어와 비교

- **Java**: 박싱이 자동(autoboxing) + Integer cache. Go보다 캐시 효과 좋음. 단 GC 압력은 유사.
- **C#**: struct vs class 명시 → 박싱 위치가 코드에 드러남.
- **Rust**: `Box`, `Rc` 명시 → 박싱이 typesystem 레벨에서 강제.
- **C++**: 박싱 개념 자체 없음 (template으로 monomorphize).

---

## 📌 핵심 정리

- **박싱**: `fmt.Sprintf`, `log.Printf`, `any` 받는 API 모두 의심. `strconv` 또는 typed logger(slog)로 대체.
- **슬라이스 grow**: capacity 미리 잡기. 1.18+ grow 곡선은 256 기준.
- **고루틴 누수**: buffered channel + ctx.Done() 또는 select. `goleak`으로 테스트, pprof로 운영 감시.
- **defer**: 1.14+ open-coded는 거의 무료. 단 루프 안 defer나 8개 초과는 여전히 heap.
- **string↔[]byte**: 안전 변환은 1KB당 ~600ns. map lookup, comparison, range는 컴파일러가 elide. unsafe는 최후 수단 + read-only 한정.
- 모든 최적화는 *측정 후 적용*. 추측은 거의 항상 틀린다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 alloc/op는?

```go
func log(id int, name string) string {
    return fmt.Sprintf("id=%d name=%s", id, name)
}
```

💡 **해설**: 최소 3 alloc — (1) `id`를 `any`로 박싱, (2) `name`은 string이라 박싱 1번(small interface 최적화 못 받음), (3) Sprintf 결과 string buffer. `strconv.AppendInt` + 직접 buffer 구성으로 1 alloc까지 감소 가능.

---

**Q2.** 다음 코드는 누수인가? 아니라면 왜?

```go
func work(jobs <-chan Job) {
    for j := range jobs {
        go process(j)
    }
}
```

💡 **해설**: `range jobs`는 sender가 `close(jobs)`하면 정상 종료. 하지만 `process`가 무한 블록하거나 context를 무시하면 그 안에서 누수. 또한 백프레셔 없는 `go process(j)`는 jobs 속도가 process 속도보다 빠르면 고루틴이 무제한 증가. semaphore 또는 worker pool 패턴이 필요.

---

**Q3.** `map[string]V`에서 lookup 시 key가 `[]byte`다. 어떻게 zero-alloc으로 lookup하는가?

💡 **해설**: Go 1.5+ 컴파일러는 `m[string(b)]` 패턴을 인식해 변환을 elide한다. 단 *정확히* 그 표현식이어야 함 — `s := string(b); m[s]`처럼 변수에 담으면 실제 변환 발생. 또는 generic으로 키 타입을 `[]byte`로 받는 hash map(`hashmap` 같은 외부 라이브러리) 사용. `unsafe.String`으로 zero-copy 변환 후 lookup도 가능하지만 위험.

---

<div align="center">

**[⬅️ 이전: 어셈블리 관찰](./04-assembly-inspection.md)** | **[홈으로 🏠](../README.md)**

</div>
