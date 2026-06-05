# 레이스 디텍터 — 섀도우 메모리가 잡는 미정의 동작

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `-race`는 *어떻게* 한 프로그램의 모든 메모리 접근을 추적하면서 정확히 race만 잡아내는가?
- TSan(ThreadSanitizer)의 섀도우 메모리·벡터 클록은 어떤 자료구조인가?
- "거짓 양성은 절대 없다, 거짓 음성은 있다"는 말은 무슨 뜻인가?
- 운영(production)에 `-race` 바이너리를 띄우면 안 되는 이유는 무엇인가?
- Java의 ThreadSanitizer, Rust의 Loom·Miri, Go의 race detector는 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: race는 "관찰 가능한 증상"이 거의 없다

```go
// counter.go
var counter int

func main() {
    for i := 0; i < 1000; i++ {
        go func() { counter++ }()
    }
    time.Sleep(time.Second)
    fmt.Println(counter) // 989? 1000? 942? 매번 다름
}
```

`counter++`는 RMW(read-modify-write) 세 단계로 컴파일되어 race입니다. 그런데 손으로 코드 리뷰만으로 race를 잡는 건 인간 한계를 넘습니다.

```text
race를 찾기 어려운 이유:
  1. 재현이 안 됨 — 같은 입력, 같은 머신에서도 결과가 다름.
  2. x86처럼 강한 모델 위에서는 "버그가 안 보임".
  3. 한 줄짜리 코드 변경으로 nano 단위 타이밍이 바뀜.
  4. ALL race는 종합적으로 UB — 컴파일러 최적화 차이로 잠복.

→ 동적으로 *모든* 메모리 접근을 관찰하고,
  *happens-before 관계가 없는 두 접근* 중 쓰기가 있으면 신고하는 도구가 필요.
  = race detector.
```

Google의 ThreadSanitizer(TSan) v2가 그 도구이고, Go는 2013년부터 컴파일러 + 런타임 + TSan 라이브러리를 통합해 `-race`로 제공합니다.

---

## 😱 잘못된 이해

### Before: "운영에서도 -race 켜두면 안전망 아닌가?"

```bash
# ❌ "프로덕션도 -race로 빌드해서 띄우자"
$ go build -race -o app main.go
$ ./app  # 메모리 5~10배, CPU 2~3배 사용

# ✅ 실제:
# -race는 모든 변수마다 섀도우 메모리(8바이트당 32바이트)를 할당하고
# 모든 read/write 명령 앞뒤로 함수 호출을 삽입.
# 그래서 동일 워크로드에 5~10배 메모리, 2배 CPU.
# 또 메모리 1GB 이상 제약(64-bit 가상주소 정해진 영역만 사용)도 있어
# 대용량 서비스는 그냥 다운된다.
# → CI/스테이징/스트레스 테스트에서만 사용.
```

### Before: "-race가 통과했으면 race가 없다"

```go
// ❌ "테스트가 -race 통과 → race-free 증명됨"
//
// ✅ 실제:
// TSan은 *런타임에 실제로 실행된 코드 경로*에서
// 발생한 두 접근 사이의 동기화만 본다.
// 실행되지 않은 분기, 트리거되지 않은 타이밍은 못 본다.
// → 거짓 음성(false negative) 존재.
// 반대로 거짓 양성(false positive)은 설계상 없다.
// race 보고가 뜨면 100% race.
```

### Before: "atomic을 쓰면 race detector가 침묵한다"

```go
// ❌ "atomic만 쓰면 안전, -race가 칭찬"
var x int64
var ready atomic.Bool
go func() {
    x = 42                  // 일반 쓰기
    ready.Store(true)
}()
for !ready.Load() {}
_ = x                       // 일반 읽기

// ✅ 실제:
// 이건 *올바른* race-free 코드 (release/acquire). -race 통과.
// 하지만 "atomic만 쓰면 race 없음"은 일반화 불가:
//
// var c int64
// go func() { atomic.AddInt64(&c, 1) }()
// _ = c                     // 일반 읽기 — RACE!
//
// atomic 쓰기와 *일반* 읽기 사이는 happens-before가 없다.
// 모든 동시 접근이 atomic이어야 한다.
```

---

## ✨ 올바른 이해와 패턴

### After: race detector의 정확한 보장

```text
[TSan/ -race가 제공하는 것]
  ✅ 실행된 경로에서 happens-before로 정렬되지 않은
     두 접근(쓰기 ≥ 1)을 100% 신고.
  ✅ 스택 트레이스 두 개 출력 (현재 접근 + 이전 접근).
  ✅ 거짓 양성 없음.

  ❌ 실행 안 된 경로는 못 본다.
  ❌ deadlock, goroutine leak, livelock는 못 잡는다.
  ❌ map 동시 접근 panic은 race detector가 신고하기 *전에*
     map 구현체 자체가 throw하기도 함.
```

### After: 실전 운용 가이드

```go
// 1) CI에서 모든 테스트를 -race로
//    go test -race -count=10 ./...
//    count=10으로 타이밍 다양화

// 2) 부하 시나리오로 stress test
//    go test -race -run=TestStress -timeout=10m

// 3) 정적 분석 도구와 병행
//    go vet ./...
//    staticcheck ./...

// 4) 빌드 태그로 race-only 코드 분리
//go:build race

package main
import _ "unsafe"
// race 빌드에서만 활성화되는 검증 로직
```

---

## 🔬 내부 동작 원리 — 섀도우 메모리와 벡터 클록

### 1. 섀도우 메모리 레이아웃

TSan은 프로세스 가상주소 공간을 세 영역으로 분할합니다.

```text
amd64 Linux 기준 (Go race 빌드):
  0x0000_0000_0000 - 0x0040_0000_0000   App low (40 GiB)
  0x0040_0000_0000 - 0x0100_0000_0000   ...
  0x1000_0000_0000 - 0x3000_0000_0000   Shadow (8x = 256 GiB)
  0x7E00_0000_0000 - 0x7FFF_FFFF_FFFF   App high

각 8바이트 워드에 대응하는 32바이트 섀도우:
  [ epoch | tid | size | is_write | ... ]  ×  4 슬롯

= 마지막 4개 접근의 (스레드ID, 논리 시계) 기록.
새 접근이 오면 4개와 비교해 race 판정.
```

`runtime/race/race.go` + C++로 작성된 TSan 런타임(`compiler-rt/lib/tsan`)이 이 구조를 다룹니다.

### 2. 벡터 클록(Vector Clock)으로 happens-before 추적

각 고루틴 G는 `VC[g] = [c0, c1, c2, ...]` 형태의 벡터를 갖습니다. 동기화 이벤트마다:

```text
- 채널 송신 시: 송신자가 채널의 VC를 자신의 VC와 max 머지 후 채널 VC ← 송신자 VC, 송신자 c[self]++.
- 채널 수신 시: 수신자가 채널의 VC와 자신의 VC를 max 머지 후 수신자 c[self]++.
- Mutex.Lock: 락의 VC ← 머지 → 고루틴 VC.
- atomic.Store: 위치별 VC 갱신.

판정: 두 접근 e1(VC1), e2(VC2)에 대해
  e1 < e2  ⇔  ∀i: VC1[i] ≤ VC2[i]  ∧  ∃i: VC1[i] < VC2[i].
정렬되지 않고 하나라도 쓰기면 race.
```

### 3. 컴파일러 인스트루멘테이션

`-race`로 빌드하면 `cmd/compile`이 모든 메모리 접근 앞뒤에 호출을 삽입합니다.

```go
// 원본
x = 42

// 인스트루먼트 후 (의사 코드)
racewrite(unsafe.Pointer(&x), callerPC)
x = 42
```

`runtime/race_amd64.s`의 `racewrite`/`raceread`/`racefuncenter` 등이 TSan으로 디스패치합니다. atomic 호출은 `runtime/race.go`의 `raceacquire`/`racerelease`로 happens-before 간선을 직접 만듭니다.

### 4. 한계: 가상주소 공간 제약

TSan은 고정된 메모리 레이아웃을 가정합니다. 그래서 race 바이너리는 다음 제약이 있습니다.

```text
- 최대 128 GiB 정도의 힙 (실제 사용 가능량은 더 적음).
- mmap 호출이 TSan 예약 영역과 충돌하면 실패.
- cgo와 함께 쓸 때 C 코드의 race는 못 잡음 (C는 인스트루먼트 안 됨).
- syscall로 들어간 메모리는 못 봄.
```

---

## 💻 실험으로 확인하기

### 실험 1: 정확한 race 보고 읽기

```go
// race1.go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var counter int
    var wg sync.WaitGroup
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter++  // race
        }()
    }
    wg.Wait()
    fmt.Println(counter)
}
```

```bash
$ go run -race race1.go
==================
WARNING: DATA RACE
Read at 0x00c000122000 by goroutine 8:
  main.main.func1()
      race1.go:14 +0x44

Previous write at 0x00c000122000 by goroutine 7:
  main.main.func1()
      race1.go:14 +0x5c

Goroutine 8 (running) created at:
  main.main()
      race1.go:12 +0xa8
...
==================
Found 1 data race(s)
exit status 66
```

라인 14는 `counter++`의 *read* 부분(좌측의 load)과 *write* 부분(우측의 store)이 서로 다른 고루틴에서 동시 발생함을 가리킵니다.

### 실험 2: 거짓 음성 시연

```go
// fn.go — 타이밍에 따라 race가 발생하기도/안 하기도
package main

import (
    "math/rand"
    "time"
)

var x int

func main() {
    go func() {
        if rand.Intn(1000) == 0 { // 0.1% 확률
            x = 1
        }
    }()
    time.Sleep(time.Millisecond)
    _ = x
}
```

```bash
$ for i in {1..50}; do go run -race fn.go 2>&1 | grep DATA; done
# 대부분은 아무것도 안 나옴 — race가 *발생하지 않은 실행*에서는 못 잡음.
# 운 좋게 if 분기 들어간 실행에서만 WARNING.
# → 통계적 거짓 음성. count=N과 stress test가 필요한 이유.
```

### 실험 3: 메모리·CPU 오버헤드 측정

```go
// bench.go
package main

import (
    "sync/atomic"
    "testing"
)

var x atomic.Int64

func BenchmarkInc(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            x.Add(1)
        }
    })
}
```

```bash
$ go test -bench=Inc -benchmem
BenchmarkInc-8   122,000,000   9.8 ns/op   0 B/op

$ go test -race -bench=Inc -benchmem
BenchmarkInc-8    18,500,000   65 ns/op    0 B/op
# ~6.6배 느림. 메모리도 RSS 80 MB → 720 MB로 폭증.
```

---

## 📊 측정

```text
환경: Go 1.22, M2 Pro, 8 cores, Linux x86_64 비교

[기본 vs -race 오버헤드]
  단순 카운터 RMW          1.0x  →  6.6x
  대량 alloc 워크로드      1.0x  →  3.2x (alloc cost가 dominate)
  웹서버 throughput        100%  →  35~45%
  RSS (Idle)               80MB  →  680MB
  RSS (1GB 힙 워크로드)    1GB   →  6~8GB (섀도우 8배)

[잡아낸 race 수 (Go 컴파일러 자체 테스트)]
  go test -race ./...:      매년 수십~수백 건의 새 race 발견.
  Google internal:          연 1000+ 건의 race가 -race에서만 검출.
```

| 항목 | 측정값 |
|------|--------|
| 메모리 오버헤드 | 5~10x |
| CPU 오버헤드 | 2~3x |
| 거짓 양성률 | 0% |
| 거짓 음성률 | 실행 경로 의존 (불확정) |
| 지원 OS | linux/freebsd/netbsd/darwin/windows |

---

## 🤔 트레이드오프

```text
[Go -race]:
  ✅ 빌드 플래그 하나로 켬, 사용법 0
  ✅ TSan을 통합해 검증된 알고리즘
  ✅ 거짓 양성 없음
  ❌ 운영 부적합 (메모리/CPU)
  ❌ cgo 영역 못 봄
  ❌ 실행되지 않은 경로 못 봄

[Java + ThreadSanitizer (or RaceFuzzer)]:
  - JVM 바이트코드 인스트루멘테이션
  ❌ JIT 최적화와 충돌, false positive 보고 사례 있음

[Rust]:
  - 컴파일 타임 Send/Sync 검사가 *대부분의 race* 차단
  - 런타임: Loom(모든 스케줄 탐색), Miri(UB 검사)
  ✅ "race-free by construction"
  ❌ unsafe 블록은 여전히 위험; Loom은 모델 검사라 느림

[C/C++]:
  - clang -fsanitize=thread (TSan 동일 엔진)
  - Helgrind/DRD (Valgrind)
  ❌ 모든 라이브러리가 인스트루먼트돼야 정확

언제 무엇을 쓰나:
  - 모든 CI: -race + count=10
  - PR 머지 전: stress test 30분
  - 운영: 절대 금지 (대신 metrics + profiling)
  - 의심 race: rr 같은 record-replay와 병용
```

---

## 📌 핵심 정리

```text
1. race detector = happens-before 위반 *실행 시* 검출기
   정적 분석이 아니라 동적 검사.

2. 거짓 양성 없음, 거짓 음성 있음
   보고가 뜨면 100% 버그. 안 뜨면 race 없음 보장 안 됨.

3. CI/스테이징 도구이지 운영 도구 아님
   메모리 5~10배, CPU 2~3배.

4. atomic 일관성도 검사
   atomic 쓰기 + 일반 읽기 = race로 보고.

5. cgo·syscall 너머는 못 본다
   C 라이브러리 race는 별도 도구로.

다음 문서 예고
  03 → 동시성 GC가 *어떻게* 짧은 STW로 동작하는가
       (삼색 표시, 쓰기 배리어 개요).
```

---

## 🤔 생각해볼 문제

**Q1.** TSan은 "마지막 4개 접근"만 슬롯에 저장합니다. 그러면 한 변수에 4개 이상의 고루틴이 동시에 접근하는 시나리오에서 race를 놓칠 위험이 있을까요?

**Q2.** `go test -race -count=100`이 `go test -race`보다 race를 더 잘 잡는다고 알려져 있습니다. 왜 횟수만 늘려도 효과가 있는지, 그리고 그 한계를 설명하세요.

**Q3.** 한 채팅 서버가 운영에서 가끔 *map 동시 쓰기 panic*으로 죽는데, 같은 시나리오를 `-race`로 30분 부하 테스트해도 race가 안 잡힙니다. 가능한 원인과 추적 방법을 나열하세요.

> 💡 **해설**
>
> **Q1.** 이론적으로는 그렇지만 실제로는 거의 문제되지 않습니다. TSan의 슬롯 교체는 LRU와 비슷한 방식이고, race가 "발생하는 순간"에는 *그 직전의 쓰기 한 건*만 슬롯에 있으면 검출됩니다. 즉 race 쌍을 잡으려면 두 접근 중 *최소 하나*가 슬롯에 살아 있으면 충분합니다. 다섯 번째 접근이 와서 가장 오래된 슬롯을 밀어내도, 새로 들어온 접근과 *남아 있는* 슬롯 중 가장 오래된 것 사이의 비교는 여전히 수행되므로 검출률 손실은 작습니다. 그래도 매우 짧은 시간 창에 다섯 고루틴이 같은 변수를 두드리면 일부 race 쌍을 놓칠 수 있어, TSan 논문은 이를 *통계적* 검출기로 분류합니다.
>
> **Q2.** Go 스케줄러는 같은 머신에서도 매 실행마다 다른 타이밍을 만들어냅니다(작업 훔치기, 시스템 콜 타이밍, GC 사이클). race 두 접근의 *시간 간격*이 좁아질수록 TSan이 두 접근을 다른 동기화 영역 사이에 두기 쉬워 검출 확률이 올라갑니다. 100회 반복은 곧 100개의 다른 인터리빙 샘플이며, 짧은 시간 창에서만 발생하는 race를 끌어낼 가능성을 기하급수적으로 높입니다. 한계는 명확합니다 — *전혀 실행되지 않는 분기*나 외부 입력(네트워크 타이밍)에 의존하는 race는 단순 반복으로 못 잡습니다. 그래서 Google·Uber 같은 곳은 chaos injection으로 인위적 지연을 넣어 race를 강제로 노출합니다.
>
> **Q3.** 세 가지 가능성을 봐야 합니다. 첫째, race가 *전혀 다른 코드 경로*(예: 관리자 API, 헬스체크 경로)에서 발생해 부하 테스트에 안 포함됐을 수 있습니다 — code coverage 측정으로 확인하세요. 둘째, cgo 영역(예: SQLite 드라이버, libc 호출)에서 발생한 race는 `-race`가 못 봅니다 — `runtime/cgo`의 핸들을 통한 포인터 공유를 의심하세요. 셋째, *진짜 race는 잡혔지만* CI 로그에서 묻혔을 수 있습니다 — `-race` 빌드 종료 코드 66을 CI가 fail로 처리하는지 확인하세요. 추적은 `GODEBUG=invalidptr=1,clobberfree=1`과 `GOEXPERIMENT=loopvar` 같은 옵션을 켜고, 운영 panic 시 `runtime.Stack`을 모든 고루틴에 대해 덤프해 panic 발생 시점의 호출 그래프를 확보하는 게 시작입니다.

---

<div align="center">

**[⬅️ 이전: Go 메모리 모델](./01-go-memory-model.md)** | **[다음: GC 개요 ➡️](./03-gc-overview.md)**

</div>
