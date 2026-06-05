# 스택 관리 — 분할 스택에서 연속 스택으로, 그리고 runtime.morestack

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 2KB로 시작한 스택이 *어떻게* 자라는가?
- `runtime.morestack`은 정확히 무엇을 하는가? 왜 함수 prologue에 있나?
- Go 1.3에서 *분할 스택을 버리고 연속 스택*으로 바꾼 이유는?
- 스택은 언제, 어떻게 *줄어드는가* (shrink)?
- 스택을 옮길 때 *기존 포인터들*은 어떻게 다 업데이트하나?

---

## 🔍 왜 이게 존재하는가

### 문제: 고루틴마다 1MB 스택 = 메모리 폭발

```go
// OS 스레드 기본 스택 1~2MB
// 100만 고루틴 × 1MB = 1TB. 불가능.

// 해결: 작게 시작해서 *필요할 때* 늘리자.
//   - 시작 2KB
//   - 함수 호출 직전 "스택 충분?" 체크
//   - 부족하면 *2배 큰 새 스택 할당 → 복사*
```

```text
스택 관리의 진화:
  ┌──────────────────────────────────────────────────┐
  │ Phase 1 (Go 1.0~1.2): 분할 스택 (Segmented)        │
  │   - 작은 청크들의 연결 리스트                       │
  │   - 부족하면 새 청크 할당                           │
  │   - "hot split" 문제: 경계에서 자주 alloc/free     │
  │                                                  │
  │ Phase 2 (Go 1.3+): 연속 스택 (Contiguous)         │
  │   - 한 덩어리 메모리                                │
  │   - 부족하면 2배 크기 새 메모리 + 통째 복사         │
  │   - hot split 사라짐, 캐시 친화성 ↑                 │
  └──────────────────────────────────────────────────┘
```

---

## 😱 잘못된 이해

### Before 1: "고루틴 스택은 OS 스택과 같다"

```go
// ❌ 잘못된 이해
// "mmap으로 1MB 잡고 가드 페이지 있는 그것"
//
// ✅ 실제:
// 고루틴 스택은 *힙*에 할당된다. (mheap)
// 작은 사이즈는 stackpool에서 캐시.
// 가드 페이지 없음 — 대신 prologue check가 그 역할.
```

### Before 2: "스택이 늘면 기존 포인터가 깨진다"

```go
// ❌ 잘못된 이해
// "복사하면 변수 주소가 바뀌니까 위험"
//
// ✅ 실제:
// runtime이 *모든 스택 내 포인터를 찾아 재작성*한다.
// 컴파일러가 stack map (어디가 포인터인지)를 만들어 둠.
// GC가 쓰는 그 메커니즘과 동일.
```

### Before 3: "스택이 한 번 크면 계속 크다"

```go
// ❌ 잘못된 이해
// "한 번 늘어난 스택은 안 줄어든다"
//
// ✅ 실제:
// GC 때 *현재 사용량의 2배* 정도가 아니면 shrink.
// 크게 잡혔다가 평소엔 적게 쓰는 G도 메모리 회수됨.
```

---

## ✨ 올바른 이해와 패턴

### After: 스택 grow의 흐름

```text
[T0] 함수 호출 직전 (prologue):

  현재 스택:                    g.stackguard0
  ┌──────────────┐ ← hi         ─ ─ ─ ─ ─ ─
  │  현재 프레임  │
  │  ...         │
  │  새 프레임?  │ ← 부족!
  ├──────────────┤
  │              │
  └──────────────┘ ← lo

  컴파일러 삽입:
    CMP SP, g.stackguard0
    JBE morestack     ; 부족 OR 선점 신호 시

[T1] morestack 호출:
  - 새 스택 (2배) 할당
  - 기존 스택 내용 복사
  - 모든 *스택 내 포인터*를 새 주소로 재작성 (adjustpointers)
  - 모든 *스택을 가리키는 외부 포인터*도 갱신 (defer, panic, ...)
  - g.stack 갱신
  - 원래 함수로 복귀 (이번엔 SP > stackguard0)

[T2] 새 스택에서 함수 진입:
  ┌──────────────┐ ← hi (새)
  │  현재 프레임  │
  │  새 프레임   │ ← 이번엔 충분
  │  ...         │
  ├──────────────┤
  │              │
  └──────────────┘ ← lo (새)
```

### After: 스택 크기 진화

```text
G 생성:        2 KB
첫 grow:       4 KB  (호출 깊이 증가)
다음 grow:     8 KB
다음 grow:    16 KB
...
최대:         1 GB (`maxstacksize`)
초과 시:      stack overflow → panic

GC 사이클 시:
  사용량 측정 → 2배 미만이면 shrink
  16 KB 쓰는데 64 KB 할당? → 16 KB (또는 8 KB)로 줄임
```

### After: 스택 메모리 구조

```text
[g.stack]
  ┌────────────────────────┐ ← stack.hi (높은 주소)
  │                        │
  │     사용 가능 영역      │
  │                        │
  │ ▼ SP (스택 포인터)      │
  │                        │
  │     현재 사용 중         │
  │                        │
  ├────────────────────────┤
  │ stackguard1            │ (cgo 등에서 사용)
  ├────────────────────────┤
  │ stackguard0            │ ← 이거 비교 → morestack
  ├────────────────────────┤
  │ 미사용 공간             │
  └────────────────────────┘ ← stack.lo (낮은 주소)

  *guard0를 0xFFF...로 만들면 항상 morestack → 선점 트릭
```

---

## 🔬 내부 동작 원리 — morestack과 stack copy

### 1. 함수 prologue 어셈블리 (amd64)

```asm
; runtime/asm_amd64.s 와 compile 생성 코드

TEXT main.foo(SB)
    CMPQ SP, 16(g)        ; g.stackguard0 와 비교
    JLS  call_morestack    ; SP <= guard → 점프
    SUBQ $framesize, SP    ; 정상: 프레임 할당
    ...
call_morestack:
    CALL runtime.morestack(SB)
    JMP  main.foo(SB)      ; 다시 시도
```

### 2. `runtime.morestack` (개념적)

```go
// runtime/stack.go
func newstack() {
    thisg := getg()

    // 1) 선점 요청인지 확인 (stackguard0 == StackPreempt)
    preempt := thisg.preempt
    if preempt {
        if !canPreemptM(thisg.m) {
            // 선점 못 함 → 그대로 리턴 (다음 기회에)
            return
        }
        // 선점 처리
        gopreempt_m(gp) // schedule()로
        return
    }

    // 2) 진짜 스택 grow
    gp := thisg.m.curg
    oldsize := gp.stack.hi - gp.stack.lo
    newsize := oldsize * 2 // ★ 2배

    if newsize > maxstacksize {
        throw("stack overflow")
    }

    // 3) 새 스택 할당, 복사, 포인터 조정
    copystack(gp, newsize)
    casgstatus(gp, _Gcopystack, _Grunning)
    gogo(&gp.sched) // 원래 함수로
}
```

### 3. `copystack` — 안전한 복사

```go
func copystack(gp *g, newsize uintptr) {
    old := gp.stack
    new := stackalloc(uint32(newsize))

    // 1) 포인터 조정 정보 준비
    var adjinfo adjustinfo
    adjinfo.old = old
    adjinfo.delta = new.hi - old.hi

    // 2) 모든 스택 프레임 순회하며 포인터 보정
    //    컴파일러가 만든 stackmap으로 어디가 포인터인지 안다
    gentraceback(gp.sched.pc, gp.sched.sp, 0, gp, 0, nil, 0x7fffffff, adjustframe, noescape(unsafe.Pointer(&adjinfo)), 0)

    // 3) defer, panic 체인의 포인터도 조정
    adjustdefers(gp, &adjinfo)
    adjustpanics(gp, &adjinfo)
    adjustsudogs(gp, &adjinfo) // chan wait queue

    // 4) 데이터 복사
    memmove(unsafe.Pointer(new.hi-used), unsafe.Pointer(old.hi-used), used)

    // 5) 스택 교체
    gp.stack = new
    gp.stackguard0 = new.lo + _StackGuard
    gp.sched.sp = new.hi - (old.hi - gp.sched.sp)

    // 6) 옛 스택 해제
    stackfree(old)
}
```

### 4. 스택 shrink (GC 시)

```go
// runtime/stack.go
func shrinkstack(gp *g) {
    oldsize := gp.stack.hi - gp.stack.lo
    used := gp.stack.hi - gp.sched.sp

    // 사용량의 4배 이상이면 절반으로 축소
    if used >= oldsize/4 {
        return
    }
    newsize := oldsize / 2
    if newsize < _StackMin {
        return
    }
    copystack(gp, newsize)
}
```

### 5. stackmap — *어디가 포인터인지* 컴파일러가 기록

```text
컴파일러 출력 예 (개념):
  func foo(x int, y *Bar) {
      var z [10]int
      var p *Baz
      // ...
  }

  frame layout:
    offset 0:  x (int, 포인터 아님)
    offset 8:  y (포인터 ★)
    offset 16: z (배열, 포인터 아님)
    offset 96: p (포인터 ★)

  stackmap (비트맵): [0, 1, 0, 0, ..., 1, 0, 0]
                          ↑           ↑
                       y가 포인터    p가 포인터

이걸로 stack grow / GC가 정확히 *포인터만* 식별/조정.
```

---

## 💻 실험으로 확인하기

### 실험 1: 깊은 재귀로 grow 관찰

```go
package main

import (
    "fmt"
    "runtime"
)

func recurse(n int) {
    var buf [128]byte
    _ = buf
    if n == 0 {
        var m runtime.MemStats
        runtime.ReadMemStats(&m)
        fmt.Printf("StackInuse at bottom: %d KB\n", m.StackInuse/1024)
        return
    }
    recurse(n - 1)
}

func main() {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    fmt.Printf("StackInuse before: %d KB\n", m.StackInuse/1024)

    done := make(chan struct{})
    go func() {
        recurse(10000) // 깊은 재귀
        close(done)
    }()
    <-done

    runtime.GC()
    runtime.ReadMemStats(&m)
    fmt.Printf("StackInuse after GC: %d KB\n", m.StackInuse/1024)
}
```

```bash
$ go run main.go
StackInuse before: 256 KB
StackInuse at bottom: 4352 KB    # 늘어남
StackInuse after GC: 256 KB      # GC가 shrink
```

### 실험 2: GODEBUG=gctrace + stackallocate

```bash
$ GODEBUG=gctrace=1 go run main.go
gc 1 @0.012s 0%: ... 0.005ms total, 0->0->0 MB, ...

# 더 자세히 (1.22+):
$ GODEBUG=stackcache=0 go run main.go
# stackpool 캐시 끄면 매번 mheap 직접 alloc
```

### 실험 3: 스택 오버플로

```go
package main

func recurse() {
    var buf [1024]byte
    _ = buf
    recurse()
}

func main() {
    recurse()
}
```

```bash
$ go run main.go
runtime: goroutine stack exceeds 1000000000-byte limit
runtime: sp=... stack=[...]
fatal error: stack overflow

# 1GB 한계 도달
```

### 실험 4: 스택 크기 조정

```go
package main

import (
    "fmt"
    "runtime/debug"
)

func main() {
    debug.SetMaxStack(64 * 1024 * 1024) // 64MB로 줄임
    fmt.Println("max stack: 64MB")
    // ... 깊은 재귀하면 더 일찍 stack overflow
}
```

---

## 📊 측정

```text
스택 grow/shrink 비용:

  grow 2 KB → 4 KB     : ~1 μs (할당 + 복사 ~32 word)
  grow 4 KB → 8 KB     : ~2 μs
  grow 64 KB → 128 KB  : ~30 μs
  grow 1 MB → 2 MB     : ~500 μs (대용량 복사)

  shrink (GC 시)       : 비슷한 비용, but GC 시간에 흡수

stackmap 메모리 비용:
  - 함수당 약 1~4 bytes 비트맵 (작음)
  - 런타임 메모리 ~수 MB (큰 프로그램)

1.4 연속 스택 도입 후 변화:
  ┌─────────────────────────────────────────┐
  │ 1.2 분할 스택  : hot split, 분기 시 ~30%  │
  │                 throughput 손실 (벤치)    │
  │ 1.3+ 연속      : hot split 해결, grow 비용│
  │                 은 ↑ but 분할 보다 +10~20%│
  │                 throughput 개선           │
  └─────────────────────────────────────────┘
```

---

## 🤔 트레이드오프

```text
[연속 스택 (Go 1.3+)]:
  ✅ Hot split 없음 — 캐시 친화적
  ✅ stack ↔ heap 경계가 명확 (포인터 조정 가능)
  ✅ shrink 가능 (메모리 회수)
  ❌ Grow 시 큰 복사 (수MB일 때 ms 단위)
  ❌ stackmap 메타데이터 필요 (컴파일러 부담)

[분할 스택 (Go 1.2, Rust 초기, GHC)]:
  ✅ Grow가 싸다 (새 청크 alloc만)
  ❌ Hot split: 경계 호출 시 청크 alloc/free 반복
  ❌ 청크 간 점프 비용

[고정 스택 (OS thread, Java platform thread)]:
  ✅ 단순, grow 없음
  ❌ 메모리 낭비 (대부분 안 쓰는 1MB)
  ❌ 수만 스레드 불가

[힙 할당 프레임 (Java Loom virtual thread)]:
  ✅ 매우 가벼움
  ✅ 동적, grow 개념 없음
  ❌ 모든 프레임이 heap → GC 부담
  ❌ JNI/native에서 pin

언제 무엇이 의미 있나:
  - 동적 호출 깊이 (재귀, 미들웨어 stack) : 연속 스택 OK
  - 매우 얕은 호출 (이벤트 루프)           : 어떤 모델이든 무관
  - 한 함수가 큰 지역 배열                 : 첫 grow 비용 주의
```

---

## 📌 핵심 정리

```text
1. 시작 2KB, 부족하면 *2배 grow*, GC 시 사용량 적으면 shrink.
2. 함수 prologue의 `CMP SP, stackguard0` 가 grow 트리거.
3. 같은 prologue가 *선점 체크* 트리거이기도 함 (stackguard0 = MAX).
4. grow는 복사 기반. stackmap으로 포인터 정확히 재작성.
5. 분할 스택(1.2) → 연속 스택(1.3+)으로 hot split 문제 해결.

이로써 Chapter 2: 고루틴과 스케줄러 완결.
다음 챕터: 메모리 모델과 동기화 (channel, mutex, atomic).
```

---

## 🤔 생각해볼 문제

**Q1.** `go func() { var x [1<<20]byte; _ = x }()` 즉 시작부터 1MB 지역 변수. 어떻게 동작하나?

**Q2.** 스택을 옮길 때, 다른 고루틴이 *이 스택의 포인터를 보고 있다면* 어떻게 되나? (예: chan에 전달한 포인터)

**Q3.** Go가 *분할 스택을 버린 결정*은 옳았다고 본다. 그 이유와, 반대 입장이 있다면 어떤 시나리오일까?

> 💡 **해설**
>
> **Q1.** 시작 2KB로 출발하지만 *그 함수의 prologue에서 morestack* 호출 → 1MB+ 스택 할당까지 grow가 여러 번 일어난다 (2 → 4 → 8 → ... → 1024 → 2048 KB). 호출 한 번에 *바로* 큰 스택 잡으려면 컴파일러가 frame size를 알고 미리 큰 스택을 잡는 최적화도 있다 (`large-frame fast path`).
>
> **Q2.** Go는 *스택에 살아있는 로컬 변수의 주소를 다른 G에게 노출*하는 것을 escape analysis로 감지해, *힙으로 escape*시킨다. 즉 chan으로 보내는 `&x`는 x가 힙에 가있다는 뜻. 따라서 스택 copy 영향 없음. 만약 escape 못 잡으면 컴파일러 버그. Go는 이 *escape analysis 의무* 덕분에 안전하게 스택을 옮길 수 있다.
>
> **Q3.** **찬성**: hot split이 마이크로벤치마크에서 30%+ 손실. 연속 스택은 평균적으로 더 빠르고 단순. **반대 시나리오**: 매우 깊은 재귀 + 빈번한 grow가 있다면 매번 큰 복사가 비싸다. 또 stackmap 없는 어셈블리 코드와 호환이 어렵다 (Plan 9 어셈블리도 영향 받음). 트레이드오프지만 *대부분의 실 워크로드*에서 연속 스택이 이긴다는 게 Go 팀의 결론.

---

<div align="center">

**[⬅️ 이전: 시스템콜과 블로킹](./05-syscall-and-blocking.md)** | **[홈으로 🏠](../README.md)**

</div>
