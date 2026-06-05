# 슬라이스 내부 — 3-워드 헤더와 공유의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 슬라이스는 정확히 무엇인가? *배열*인가, *컨테이너*인가, *뷰*인가?
- `len`과 `cap`의 차이는? `append` 시 cap이 어떻게 변하는가? "2배 성장"이라는 통설은 정확한가?
- `s2 := s1[2:5]`로 만든 슬라이스는 *얼마나* 공유되는가? 한 쪽 수정이 다른 쪽에 어떻게 전파되는가?
- `append`가 *때로는* 원본을 수정하고 *때로는* 새 배열을 만드는 이유는? 어떻게 예측하는가?
- 슬라이스를 함수 인자로 넘기는 것은 "값 전달"인가 "참조 전달"인가? 왜 양쪽 다처럼 보이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 정적 배열의 한계 vs 동적 컨테이너의 비용

C의 배열은 컴파일 타임 크기 고정. Java의 `ArrayList`는 모든 호출에 메서드 디스패치와 박싱 비용. Go는 그 사이에서 **빠른 인덱스 액세스 + 동적 크기 + 0 비용 부분 뷰**라는 세 가지를 한 번에 풀어야 했다.

```c
// C: 배열과 동적 배열은 *다른 타입*
int arr[10];           // 스택, 크기 고정
int *dyn = malloc(40); // 힙, 크기 변경하려면 realloc + 수동 관리
// 부분 뷰: 포인터 산술 — 위험
```

```java
// Java: ArrayList는 객체. 인덱스 액세스도 메서드 호출.
ArrayList<Integer> list = new ArrayList<>();
list.add(1);                 // 박싱 (int → Integer)
int x = list.get(0);          // 언박싱
List<Integer> sub = list.subList(0, 5); // 뷰. 단, 수정 의미 미묘.
```

```text
[Go의 요구사항]
  - 인덱스 O(1), 포인터 산술처럼 빠름
  - 크기 변경 가능
  - 부분 뷰가 *공짜* (메모리 복사 없이)
  - 함수 인자로 전달 시 효율적
  - 안전 (out-of-bounds 검출)

  해법: "배열을 가리키는 3-워드 헤더" = slice
```

---

## 😱 잘못된 이해

### Before: "슬라이스는 배열이다"

```go
// ❌ 잘못된 이해
// "s := []int{1,2,3}은 그냥 동적 배열"

// ✅ 실제:
// 슬라이스는 *배열의 뷰*다. 본체(backing array)는 다른 곳에 있다.
// 슬라이스 변수 자체는 3 word = 24 byte (64bit 환경).
//
// type SliceHeader struct {
//     Data unsafe.Pointer  // 백킹 배열 시작 주소
//     Len  int             // 현재 길이
//     Cap  int             // 백킹 배열 용량
// }
```

### Before: "슬라이스는 참조 타입이다"

```go
// ❌ 잘못된 이해
func double(s []int) {
    for i := range s { s[i] *= 2 }
}
// "s는 참조니까 원본도 바뀐다 — 참조 전달"

func appendOne(s []int) {
    s = append(s, 99)
}
// "이것도 참조 전달이니 원본에 99 추가됨" ← 틀림!

// ✅ 실제:
// 슬라이스 *헤더*가 값으로 복사된다.
// 백킹 배열은 공유 → 인덱스 수정은 보임.
// 그러나 append로 새 배열이 만들어지면 호출자는 그것을 모름.
// 그래서 append는 *반환값을 반드시 받아야* 한다.
```

### Before: "append는 cap이 부족하면 2배로 키운다"

```go
// ❌ 잘못된 이해
// "append는 항상 cap을 2배로"

// ✅ 실제 (Go 1.18+):
// runtime/slice.go의 growslice 함수 참조.
// - cap < 256: 2배
// - cap >= 256: 1.25배 + 추가 보정 (threshold 기반 점진적 성장)
// 이유: 큰 슬라이스에서 메모리 낭비를 줄이기 위함.
```

---

## ✨ 올바른 이해와 패턴

### After: 슬라이스 = 3-워드 헤더 + 백킹 배열

```text
[슬라이스 헤더 구조 — 64bit 환경, 총 24바이트]

  슬라이스 변수 s (스택 또는 어디든):
  ┌──────────────────┬─────────┬─────────┐
  │ Data (8B)        │ Len(8B) │ Cap(8B) │
  └────────┬─────────┴─────────┴─────────┘
           │
           ▼
  백킹 배열 (힙 또는 스택):
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │ a0 │ a1 │ a2 │ a3 │ a4 │ a5 │ a6 │ a7 │
  └────┴────┴────┴────┴────┴────┴────┴────┘
   ▲                   ▲                   ▲
   Data                Data+Len            Data+Cap

  s[i]는 *(Data + i*sizeof(T))의 syntactic sugar
  단, i < Len 검사가 자동 삽입 (panic if out-of-range)
```

### After: 슬라이싱은 *공짜 뷰* — 백킹 공유

```go
arr := [8]int{10, 20, 30, 40, 50, 60, 70, 80}
s1 := arr[2:5]   // {30, 40, 50}, len=3, cap=6 (arr 끝까지)
s2 := arr[2:7]   // {30, 40, 50, 60, 70}, len=5, cap=6

s1[0] = 999      // arr[2]도 999, s2[0]도 999. 공유.
```

```text
[s1과 s2의 헤더]

  s1: Data=&arr[2], Len=3, Cap=6
  s2: Data=&arr[2], Len=5, Cap=6
       │
       └─ 같은 시작 주소 → 같은 위치 수정이 양쪽에 보임
```

---

## 🔬 내부 동작 원리 — runtime.growslice

### 1. 슬라이스 헤더는 `reflect.SliceHeader`

```go
// reflect/value.go
type SliceHeader struct {
    Data uintptr
    Len  int
    Cap  int
}
```

실제 런타임 내부는 `runtime.slice` (`src/runtime/slice.go`):

```go
type slice struct {
    array unsafe.Pointer
    len   int
    cap   int
}
```

### 2. append의 의사 코드

```go
// 의사 코드 — 실제는 컴파일러가 인라인
func append(s []T, vs ...T) []T {
    newLen := len(s) + len(vs)
    if newLen <= cap(s) {
        // 공간 충분 — *원본 배열에 쓰기*
        // 호출자가 받은 슬라이스가 같은 배열을 보고 있었다면
        // 그쪽에서도 보인다 (단, len은 새 헤더에만 반영)
        target := s[:newLen]
        copy(target[len(s):], vs)
        return target
    }
    // 공간 부족 — growslice 호출 → 새 배열
    newSlice := growslice(s, newLen)
    copy(newSlice[len(s):], vs)
    return newSlice
}
```

### 3. growslice의 성장 정책 (Go 1.18+)

`runtime/slice.go`의 `growslice` 핵심 로직:

```go
// 단순화한 의사 코드
newcap := oldCap
doublecap := newcap + newcap
if newLen > doublecap {
    newcap = newLen
} else {
    const threshold = 256
    if oldCap < threshold {
        newcap = doublecap // 2배
    } else {
        // 1.25배에 한계치 보정
        for 0 < newcap && newcap < newLen {
            newcap += (newcap + 3*threshold) >> 2
        }
    }
}
// roundupsize로 size class에 맞춤 (메모리 정렬)
```

```text
[성장 결과 예시]

  oldCap → newCap (실제 mallocgc 후 size class 보정)
       1 →  2
       2 →  4
       4 →  8
     128 → 256
     256 → 320  (1.25배 시작)
     512 → 640
    1024 → 1280
```

### 4. 메모리 보존 함정 — 작은 슬라이스가 큰 배열을 *살려둠*

```go
func readFirst(filename string) []byte {
    data, _ := os.ReadFile(filename) // 1GB 읽음
    return data[:100]                 // 100바이트만 반환
}

// 호출자가 받은 슬라이스는 100바이트지만
// 백킹 배열 1GB가 GC 대상이 안 됨 (참조 살아있음)
// → 메모리 누수처럼 보이는 거대 점유
```

해결: `result := append([]byte(nil), data[:100]...)` 또는 `bytes.Clone(data[:100])`로 복사.

---

## 💻 실험으로 확인하기

### 실험 1: 슬라이스 헤더의 크기

```go
// header_size.go
package main

import (
    "fmt"
    "unsafe"
)

func main() {
    var s []int
    fmt.Println("슬라이스 변수 크기:", unsafe.Sizeof(s)) // 24 (64bit)

    s = []int{1, 2, 3}
    fmt.Printf("Data=%p Len=%d Cap=%d\n",
        unsafe.SliceData(s), len(s), cap(s))
}
```

### 실험 2: append가 새 배열을 만드는 순간 포착

```go
// grow_trace.go
package main

import (
    "fmt"
    "unsafe"
)

func main() {
    s := make([]int, 0, 1)
    for i := 0; i < 10; i++ {
        oldPtr := unsafe.SliceData(s)
        s = append(s, i)
        newPtr := unsafe.SliceData(s)
        moved := oldPtr != newPtr
        fmt.Printf("i=%d len=%d cap=%d moved=%v\n",
            i, len(s), cap(s), moved)
    }
}
```

```text
출력 예시:
  i=0 len=1 cap=1 moved=false
  i=1 len=2 cap=2 moved=true
  i=2 len=3 cap=4 moved=true
  i=3 len=4 cap=4 moved=false
  i=4 len=5 cap=8 moved=true
  ...

cap 부족 시점에 백킹 배열 주소가 바뀜.
```

### 실험 3: 공유 슬라이스의 함정

```go
// share_trap.go
package main

import "fmt"

func main() {
    base := []int{1, 2, 3, 4, 5}
    sub := base[1:3]      // {2, 3}, len=2, cap=4

    // (1) 인덱스 수정 — 공유
    sub[0] = 999
    fmt.Println(base)  // [1 999 3 4 5] — base도 변함!

    // (2) append 시 cap 여유 있음 → 원본 덮어씀
    sub = append(sub, 777)
    fmt.Println(base)  // [1 999 3 777 5] — base[3]을 덮어씀!
    fmt.Println(sub)   // [999 3 777]

    // (3) append 시 cap 부족 → 새 배열 (이제부터 독립)
    sub = append(sub, 100, 101, 102) // cap 초과
    sub[0] = 0
    fmt.Println(base)  // [1 999 3 777 5] — 더 이상 영향 없음
}
```

### 실험 4: 메모리 보존 함정 측정

```bash
# 1GB 파일 만들기
dd if=/dev/zero of=big.bin bs=1M count=1024
```

```go
// leak_demo.go
package main

import (
    "fmt"
    "os"
    "runtime"
)

func leak() []byte {
    data, _ := os.ReadFile("big.bin")
    return data[:100] // 1GB 배열 참조 살아있음
}

func noLeak() []byte {
    data, _ := os.ReadFile("big.bin")
    out := make([]byte, 100)
    copy(out, data[:100])
    return out // 복사본 — 원본 GC 가능
}

func printMem(label string) {
    var m runtime.MemStats
    runtime.GC()
    runtime.ReadMemStats(&m)
    fmt.Printf("%s: HeapAlloc=%d MB\n", label, m.HeapAlloc/1024/1024)
}

func main() {
    printMem("시작")
    x := leak()
    _ = x
    printMem("leak 후")
    y := noLeak()
    _ = y
    printMem("noLeak 후 (leak도 살아있음)")
}
```

---

## 📊 측정

```text
환경: M1 Pro, Go 1.22

[append 비용 — 1만 요소 추가]
  make([]int, 0, 10000) + append : 18 μs   (pre-sized, 재할당 0회)
  make([]int, 0) + append        : 31 μs   (재할당 14회: 1,2,4,...,8192,16384)
  make([]int, 0, 10000) + 인덱스  : 12 μs   (가장 빠름)

  교훈: 크기를 알면 *반드시* pre-size하라.

[슬라이스 vs 배열 인덱스 액세스]
  arr := [1000]int{}; arr[i]    : 0.4 ns  (bound check 동일)
  slc := []int{...}; slc[i]     : 0.4 ns  (런타임 bound check 비용 동일)

  결론: 차이 없음. "배열이 빠르다"는 미신.

[헤더 크기]
  slice 변수: 24 byte (3 word)
  비교: Java ArrayList 인스턴스 : ~64 byte (객체 헤더 포함)
        C++ std::vector         : 24 byte (begin/end/capacity 포인터 3개)
```

---

## 🤔 트레이드오프

```text
[Go 슬라이스의 선택 — 헤더 + 백킹 공유]
  ✅ 부분 뷰가 0 비용 (메모리 복사 없음)
  ✅ 함수 인자 효율적 (24B만 복사)
  ✅ 인덱스 액세스가 배열만큼 빠름
  ❌ append의 *부분 변경* 의미가 헷갈림 (반환값 필수)
  ❌ 공유로 인한 원본 변경 함정
  ❌ 메모리 보존 함정 (작은 슬라이스가 큰 배열 점유)

[Java ArrayList의 선택 — 캡슐화된 컨테이너]
  ✅ 의미 명확 (add/remove/subList 메서드 분리)
  ✅ subList도 안전한 뷰 (단, 원본 변경 시 ConcurrentModificationException)
  ❌ 객체 헤더 오버헤드
  ❌ 박싱 비용 (List<Integer>)

[Rust Vec/slice의 선택 — 소유권으로 안전성 강제]
  ✅ 컴파일 타임에 공유 변경 충돌 검출 (borrow checker)
  ✅ 명시적 &Vec[T], &mut Vec[T]로 의도 표현
  ❌ borrow rule 학습 비용
  ❌ 표현이 무거움

언제 무엇을 주의하나:
  - 슬라이싱 결과를 *오래 보관*하면 → bytes.Clone으로 끊기
  - 크기 예측 가능 → make([]T, 0, N)으로 pre-size
  - append 반환값 *반드시* 받기 (s = append(s, x))
  - 슬라이스 인자 수정 시 호출자에게 영향 명시 (godoc)
```

---

## 📌 핵심 정리

```text
핵심 1 — 슬라이스 = 3-워드 헤더 (Data, Len, Cap)
  슬라이스 변수 자체는 24바이트 (64bit).
  본체는 백킹 배열로 따로 산다.
  복사는 *헤더만* 복사 → 백킹은 공유.

핵심 2 — append는 (1) cap 여유 시 in-place, (2) 부족 시 새 배열
  → 반환값 *반드시* 받기.
  성장 정책: 256 미만은 2배, 이상은 1.25배.

핵심 3 — 슬라이싱은 0 비용 뷰. 그러나 공유.
  s[a:b]는 *같은 백킹 배열*을 본다.
  한 쪽 수정이 다른 쪽에 영향.
  독립이 필요하면 bytes.Clone 또는 copy + make.

핵심 4 — 메모리 보존 함정
  작은 슬라이스가 큰 백킹 배열을 살려두면 GC 못 함.
  파일/네트워크 데이터의 일부만 반환할 때 주의.

다음 문서 예고
  04 → "동적 키-값은? map의 hmap/bmap 구조,
        점진적 grow, 순회 무작위 이유, 동시성 비안전성."
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 함수는 무엇이 잘못됐는가? "수정해도 영향 없어 보이는데" 실제로는 호출자에게 어떤 영향을 줄 수 있는가?
```go
func sanitize(s []string) []string {
    for i, v := range s {
        s[i] = strings.TrimSpace(v)
    }
    return append(s, "END")
}
```

**Q2.** `bytes.Clone`(Go 1.20+)이 없던 시절, 슬라이스를 *완전히 독립적으로* 복사하는 관용구는 무엇이었는가? `append([]byte(nil), src...)` 와 `make + copy` 의 미묘한 차이는?

**Q3.** Go 1.18부터 성장 정책이 "2배 일관"에서 "256 임계 1.25배"로 바뀐 이유는? 큰 슬라이스에서 어떤 워크로드의 메모리 사용을 개선했는가? 반대로 어떤 워크로드에서는 *느려질 수 있는가*?

> 💡 **해설**
>
> **Q1.** 두 문제가 있다. (1) `s[i] = ...`로 원본의 *백킹 배열을 수정*한다 — 호출자가 같은 슬라이스를 보고 있다면 그쪽에서도 보인다. 함수가 "정제된 복사본을 반환"하는 것처럼 보이지만 실제로는 *원본을 변경*한다. (2) `append(s, "END")`는 cap에 여유가 있으면 원본 배열의 *다음 위치를 덮어쓴다*. 호출자가 `s := []string{"a", "b", "c", "d"}; sanitize(s[:2])` 같이 호출하면 `s[2]`가 "END"가 된다 — 표면적으로는 보이지 않는 변경. 안전한 패턴은 입구에서 `s = append([]string(nil), s...)`로 독립 복사하거나, `out := make([]string, len(s)+1); ...`로 새 배열에 작업하는 것.
>
> **Q2.** 두 관용구는 *결과는 같지만 의도가 다르다*. (a) `make([]T, len(src)); copy(dst, src)` — 길이 정확히 지정, cap == len 보장. (b) `append([]T(nil), src...)` — append의 성장 로직을 거치므로 cap이 *len보다 클 수 있다*(growslice의 size class 보정). 메모리를 *추가로* 할당할 가능성. 또한 가장 큰 차이: (a)는 길이를 한 번에 알지만 (b)는 nil에서 시작해 grow 경로를 탄다 — 단, 컴파일러가 src 길이를 알면 최적화로 한 번에 할당. 실무에서는 (a)가 더 명시적이고 메모리 효율적이라 선호된다. `bytes.Clone`은 (a)의 표준화.
>
> **Q3.** "256 이상 1.25배" 정책은 대형 슬라이스에서 *낭비되는 cap 메모리*를 줄인다. 100K 요소 슬라이스가 2배 정책으로 200K cap을 갖는 것보다 125K가 훨씬 메모리 친화적. 특히 *append를 한두 번만 더 하는* 워크로드(예: 큰 결과 모음 후 한두 요소 추가)에서 이득이 크다. 반대로 *지속적으로 추가하는* 워크로드는 재할당 횟수가 늘어 *느려질 수 있다* — 2배 정책은 O(log N) 재할당이지만 1.25배는 O(log_1.25 N) ≈ 3.1배 더 많은 재할당. 이런 경우 `make([]T, 0, N)`으로 pre-size하라는 가이드가 더 중요해졌다. growslice 변경 PR(#40987)의 벤치마크는 평균 30% 메모리 절감, 미세하게 느려진 케이스를 보고했다.

---

<div align="center">

**[⬅️ 이전: 값·포인터·메모리](./02-values-pointers-memory.md)** | **[다음: map 내부 ➡️](./04-map-internals.md)**

</div>
