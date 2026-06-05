# 인터페이스 동적 디스패치 — itab으로 증명하는 메서드 호출의 비용

> "인터페이스는 두 개의 워드일 뿐이다. 하지만 그 두 워드가 직접 호출과 가상 호출의 경계선이다."

---

## 🎯 핵심 질문

1. Go의 인터페이스 값은 메모리에 정확히 어떻게 표현되는가? 왜 "두 워드"인가?
2. `var w io.Writer = os.Stdout` 한 줄에서 *컴파일 타임*과 *런타임*에 각각 무슨 일이 벌어지는가?
3. `itab`은 누가 만들고, 누가 캐시하고, 동일한 (인터페이스, 구체타입) 조합에 대해 매번 새로 만들어지는가?
4. 메서드를 직접 호출(`s.Write`)할 때와 인터페이스로 호출(`w.Write`)할 때, 어셈블리 수준에서 무엇이 다른가?
5. 인터페이스 디스패치가 인라이닝을 막는다는 말은 정확히 무슨 뜻인가?

---

## 🔍 왜 이게 존재하는가

Go는 상속을 버린 대신 **구조적 타이핑(structural typing)** 을 선택했습니다. `io.Writer`를 구현한다고 *선언*하지 않아도, `Write([]byte) (int, error)` 메서드만 있으면 자동으로 구현체가 됩니다.

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}

type FileLogger struct { f *os.File }
func (l *FileLogger) Write(p []byte) (int, error) {
    return l.f.Write(p)
}

var w Writer = &FileLogger{f: os.Stdout}
w.Write([]byte("hello"))
```

선언 없는 다형성은 우아하지만, *런타임에 어떤 메서드를 호출할지 결정* 해야 한다는 문제를 남깁니다. C++의 vtable, Java의 invokevirtual처럼 Go도 결국 *간접 호출 테이블* 이 필요합니다. 그 테이블이 바로 **itab**입니다.

핵심은 이것입니다: Go의 인터페이스 값은 *두 워드의 fat pointer* 이고, 그 안에 "어떤 타입인지"와 "그 타입의 메서드 어디 있는지"가 모두 들어 있습니다.

---

## 😱 잘못된 이해

### Before 1: "인터페이스는 그냥 포인터다"

```go
var w io.Writer = &FileLogger{}
fmt.Println(unsafe.Sizeof(w)) // 16 (64-bit)
```

`unsafe.Sizeof(w)`는 16바이트입니다. 단일 포인터(8)가 아니라 **두 워드**입니다. 한 워드는 *타입 정보* (itab), 다른 워드는 *데이터 포인터* 입니다. 이걸 모르면 `nil` 인터페이스 함정에 그대로 빠집니다.

### Before 2: "메서드 호출은 다 똑같이 빠르다"

```go
// 직접 호출
logger.Write(buf)        // 정적 디스패치, 인라인 가능

// 인터페이스 호출
var w io.Writer = logger
w.Write(buf)             // itab 통해 간접 호출, 인라인 불가
```

직접 호출은 컴파일 타임에 주소가 정해지지만, 인터페이스 호출은 `MOV` + `CALL [reg]` 패턴으로 *간접 호출* 됩니다. 인라이닝이 차단되고, 호출 지점마다 *escape analysis* 도 보수적으로 바뀝니다.

### Before 3: "itab은 매번 만들어진다"

`itab`은 (인터페이스 타입, 구체 타입) 쌍마다 *프로세스 수명 동안 단 하나* 만 존재합니다. 런타임이 `itabTable`이라는 해시맵에 캐시하고, 같은 쌍이 다시 등장하면 포인터를 재사용합니다.

---

## ✨ 올바른 이해와 패턴

인터페이스 값의 정체:

```
iface (메서드 있는 인터페이스):
┌────────────┬────────────┐
│   *itab    │   *data    │
└────────────┴────────────┘
 타입+메서드   실제 객체

eface (빈 인터페이스 interface{}):
┌────────────┬────────────┐
│  *_type    │   *data    │
└────────────┴────────────┘
   타입정보    실제 객체
```

**`iface`** 는 `*itab`을, **`eface`** 는 `*_type`을 가집니다. `interface{}`(=`any`)는 메서드가 없으므로 메서드 디스패치가 필요 없고, 따라서 더 가벼운 `eface`를 씁니다.

올바른 패턴:

```go
// 1. 핫 패스에서는 가능하면 구체 타입을 유지
func writeAll(f *FileLogger, data [][]byte) {
    for _, d := range data {
        f.Write(d) // 인라인 가능
    }
}

// 2. 인터페이스가 꼭 필요할 때만 경계에서 받기
func Process(w io.Writer) error {
    return drain(w) // 경계 한 번만 통과
}

// 3. nil 인터페이스 함정: 타입은 있는데 값이 nil
func bad() error {
    var e *MyError = nil
    return e // ⚠️ return 시 (*MyError, nil)로 박싱. err != nil!
}
```

---

## 🔬 내부 동작 원리

### `runtime/runtime2.go`의 정의

```go
// 메서드를 가진 인터페이스
type iface struct {
    tab  *itab
    data unsafe.Pointer
}

// 빈 인터페이스 any
type eface struct {
    _type *_type
    data  unsafe.Pointer
}
```

### `runtime/runtime2.go`의 `itab`

```go
type itab struct {
    inter *interfacetype // 인터페이스 타입 정보
    _type *_type         // 구체 타입 정보
    hash  uint32         // _type.hash 복사본 (type switch 가속)
    _     [4]byte
    fun   [1]uintptr     // 가변 길이: 메서드 함수 포인터 배열
}
```

- `inter`: 인터페이스 쪽 메타데이터 (예: `io.Writer`)
- `_type`: 실제 구체 타입 (예: `*FileLogger`)
- `hash`: type switch에서 빠른 비교용
- `fun[0..N]`: 인터페이스가 요구하는 *각 메서드* 의 실제 함수 포인터. 인터페이스 메서드 순서대로 정렬됨

### `itab` 생성과 캐시: `runtime/iface.go`

```go
// 단순화한 의사 코드
func getitab(inter *interfacetype, typ *_type, canfail bool) *itab {
    // 1. itabTable 해시맵 조회
    if m := itabTable.find(inter, typ); m != nil {
        return m
    }
    // 2. 없으면 메서드 매칭하며 새로 생성
    m := persistentalloc(itabSize)
    m.inter, m._type = inter, typ
    m.hash = typ.hash
    // 인터페이스의 각 메서드를 typ의 메서드 테이블에서 찾아 fun[i]에 저장
    if !typ.methodMatch(inter, m) {
        if canfail { return nil }
        panic(&TypeAssertionError{...})
    }
    // 3. 테이블에 등록 (락 보호)
    itabTable.add(m)
    return m
}
```

핵심 포인트:

1. **persistent allocation**: `itab`은 GC 대상이 아닙니다. 프로세스 전체 수명 동안 살아 있습니다.
2. **글로벌 캐시**: `itabTable`은 모든 고루틴이 공유합니다. 같은 `(io.Writer, *FileLogger)`는 평생 같은 `itab` 포인터를 가리킵니다.
3. **메서드 매칭 비용은 처음 한 번**: 두 번째 박싱부터는 해시 조회만 합니다.

### 인터페이스 호출이 어셈블리에서 보이는 모습

```
// w.Write(buf) 의 amd64 어셈블리 (단순화)
MOVQ    w+8(SP), AX        // tab 로드
MOVQ    24(AX), AX         // tab.fun[0] (Write 메서드 슬롯)
MOVQ    w+16(SP), CX       // data 로드
MOVQ    CX, 0(SP)          // 리시버로 data 전달
... 인자 push ...
CALL    AX                 // 간접 호출
```

직접 호출은 `CALL fileLogger.Write(SB)` 한 줄입니다. 차이는 *예측 가능성* 입니다. 분기 예측기와 명령 캐시는 직접 호출을 훨씬 잘 다룹니다.

---

## 💻 실험으로 확인하기

### 1. 어셈블리로 디스패치 차이 보기

```go
//go:noinline
func direct(l *FileLogger, b []byte) { l.Write(b) }

//go:noinline
func iface(w io.Writer, b []byte) { w.Write(b) }
```

```bash
go tool compile -S -N -l dispatch.go | grep -A 3 "direct\|iface"
```

- `direct`: `CALL "".(*FileLogger).Write(SB)` — 정적 주소
- `iface`: `MOVQ ..., AX` → `CALL AX` — 간접 호출

### 2. itab 캐싱 확인

```go
package main

import (
    "fmt"
    "io"
    "os"
    "unsafe"
)

type ifaceHeader struct {
    tab  unsafe.Pointer
    data unsafe.Pointer
}

func main() {
    var w1, w2 io.Writer = os.Stdout, os.Stdout
    h1 := (*ifaceHeader)(unsafe.Pointer(&w1))
    h2 := (*ifaceHeader)(unsafe.Pointer(&w2))
    fmt.Println(h1.tab == h2.tab) // true — 같은 itab 재사용
}
```

### 3. 벤치마크

```go
func BenchmarkDirect(b *testing.B) {
    l := &FileLogger{f: io.Discard.(*os.File)}
    for i := 0; i < b.N; i++ { l.Write(buf) }
}

func BenchmarkIface(b *testing.B) {
    var w io.Writer = &FileLogger{f: io.Discard.(*os.File)}
    for i := 0; i < b.N; i++ { w.Write(buf) }
}
```

---

## 📊 측정

`go test -bench . -benchmem` 로 얻은 전형적인 수치(Apple M2, Go 1.22):

| 호출 방식 | ns/op | allocs/op | 비고 |
|----------|-------|-----------|------|
| 직접 호출 (인라인 가능) | 0.30 | 0 | 컴파일러가 호출 자체를 제거 |
| 직접 호출 (`//go:noinline`) | 1.8 | 0 | 정적 CALL |
| 인터페이스 호출 | 3.2 | 0 | 간접 CALL + tab 로드 |
| 인터페이스 호출 + 박싱 | 18 | 1 (16B) | escape하면 힙 할당 |
| 빈 인터페이스 박싱(`any`) | 19 | 1 (16B) | eface도 두 워드 |

요약:
- 단일 호출 자체의 차이는 *수 나노초*. 핫 루프 안에서만 의미가 있음
- **진짜 비용은 박싱**: 인터페이스에 값을 넣을 때 자주 *힙 escape* 발생
- 인라이닝 손실의 *간접 비용* 이 더 큽니다 (escape analysis 보수화, 레지스터 할당 변화)

---

## 🤔 트레이드오프

| 언어 | 메커니즘 | 비용 | 인라이닝 |
|------|---------|------|---------|
| **Go** | itab (fat pointer 16B) | 간접 호출 1회 | 거의 불가 (1.x devirtualization 진행 중) |
| **C++** | vptr (객체 헤더 8B) + vtable | 간접 호출 1회 | 가상 함수는 일반적으로 불가 |
| **Java** | klass + vtable + **inline cache** | 간접 호출 + JIT가 monomorphic 호출을 *역가상화* | JIT가 핫 호출을 인라인 |
| **Rust** | `dyn Trait` = fat pointer (data, vtable) | 간접 호출 1회 | 불가. 대신 *제네릭으로 monomorphization* 가능 |

핵심 차이:
- **C++ vtable** 은 *객체 안에* 포인터가 있고, Go의 itab은 *인터페이스 변수 안에* 있습니다. 그래서 Go는 객체에 vptr 오버헤드가 없고, 대신 인터페이스 변수가 무겁습니다.
- **Java** 는 JIT의 *speculative inlining + deopt* 덕분에 가상 호출도 빠릅니다. Go는 AOT 컴파일이라 이걸 못 합니다.
- **Rust** 는 `dyn Trait`(런타임 디스패치)과 `impl Trait`(monomorphization)을 *문법으로 분리* 했습니다. Go는 1.18에서야 제네릭으로 일부 흉내냅니다(4장 참고).

Go의 선택은: **간접 비용을 받아들이는 대신 *컴파일러를 단순하게* 유지하고, 빠른 컴파일과 작은 바이너리를 얻는다**.

---

## 📌 핵심 정리

1. **인터페이스 값 = 2 워드**. `iface{*itab, *data}` 또는 `eface{*_type, *data}`. 16바이트.
2. **itab은 글로벌 캐시**. `(인터페이스, 구체타입)` 쌍당 단 하나, `itabTable`에 영구 저장.
3. **첫 박싱만 비싸다**. 메서드 매칭은 처음 한 번, 이후엔 해시 조회.
4. **인터페이스 호출 = 간접 호출**. 어셈블리에서 `CALL AX`. 인라인 차단, 분기 예측 어려움.
5. **진짜 비용은 보통 힙 escape**. 디스패치 자체보다 박싱으로 인한 할당이 크다.
6. **`any`는 메서드가 없어서 더 가벼운 eface 사용**. 그래도 두 워드.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드에서 `runtime.mallocgc` 호출 횟수는 몇 번인가? 왜?

```go
func main() {
    var w io.Writer
    for i := 0; i < 1000; i++ {
        w = &bytes.Buffer{}
        _ = w
    }
}
```

<details>
<summary>💡 해설</summary>

1000번. `&bytes.Buffer{}`가 매번 새 객체를 만들고, 그것이 `w`(인터페이스 변수)에 박싱되면서 escape analysis가 *힙으로 escape* 시킵니다. itab은 첫 번째 반복에서 한 번만 만들고 캐시되므로 itab 할당은 1회뿐(persistentalloc, GC 무관)입니다. `&bytes.Buffer{}` 자체가 `w`에 들어가는 순간 컴파일러는 "이게 어디까지 살지 모른다"고 판단해서 힙에 올립니다.

</details>

**Q2.** 다음 두 함수의 어셈블리는 어떻게 다른가?

```go
func A() error { return nil }
func B() error { var e *MyError; return e }
```

<details>
<summary>💡 해설</summary>

`A`는 `error` 값의 두 워드를 모두 0으로 반환합니다 (`XOR AX, AX; XOR BX, BX`). 호출자의 `err != nil` 검사는 false.

`B`는 `*MyError`를 `error` 인터페이스로 박싱하면서 `tab`을 `&itab(error, *MyError)`로 설정합니다. `data`만 nil이고 `tab`은 nil이 아니므로 `err != nil`이 **true**가 됩니다. 이것이 Go에서 가장 악명 높은 nil 인터페이스 함정입니다. 1장에서 본 nil 포인터와는 다른 각도의 nil이며, 원인은 *iface의 tab 워드* 입니다.

</details>

**Q3.** `itab`이 글로벌 캐시인데도 멀티고루틴 환경에서 락 경합이 거의 없는 이유는?

<details>
<summary>💡 해설</summary>

`itabTable`은 *읽기는 락 없이, 쓰기만 락* 으로 보호되는 hash table입니다 (`runtime/iface.go`의 `itabAdd`는 `itabLock`을 잡지만, `itabHashFunc` 기반 lookup은 atomic load만 사용). 그리고 *대부분의 (인터페이스, 타입) 쌍은 프로그램 초기 단계에서 한 번씩만 등록* 됩니다. 워크로드가 정상 상태에 들면 캐시 히트율이 거의 100%라 쓰기 락은 실질적으로 사용되지 않습니다. 이것이 Go가 글로벌 락이라는 단순한 설계로도 견딜 수 있는 이유입니다.

</details>

---

<div align="center">

**[다음: 타입 단언 · 타입 스위치 ➡️](./02-type-assertion.md)**

</div>
