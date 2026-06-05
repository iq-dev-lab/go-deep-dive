# 임베딩 — 상속이 아닌 구성, 메서드 승격의 실체

> "Go는 상속을 거부했지만, 그 빈자리를 *임베딩* 이라는 다른 메커니즘으로 채웠다. 이름은 비슷해도, 동작 원리는 전혀 다르다."

---

## 🎯 핵심 질문

1. 임베딩은 컴파일러가 어떻게 처리하는가? 메서드는 *복사* 되는가, *위임* 되는가?
2. 메서드 승격(promotion)은 어디서 일어나는가? 컴파일 타임인가 런타임인가?
3. 두 임베디드 타입이 같은 메서드를 가지면 어떻게 되는가? 정확히 어디서 에러가 나는가?
4. 인터페이스 임베딩(`type ReadWriter interface { Reader; Writer }`)은 메서드 집합을 어떻게 합치는가?
5. 임베딩된 타입을 인터페이스로 사용할 때, vtable은 어떻게 구성되는가?

---

## 🔍 왜 이게 존재하는가

OOP에서 코드 재사용의 전통적 답은 *상속* 입니다. 하지만 상속은 강한 결합, 깨지기 쉬운 base class, 다이아몬드 문제를 끌고 옵니다. Go의 답은 **구성을 문법적으로 편하게 만드는 것**입니다.

```go
type Logger struct{ prefix string }
func (l *Logger) Log(msg string) {
    fmt.Println(l.prefix, msg)
}

type Server struct {
    *Logger          // 임베딩: 익명 필드
    addr string
}

s := &Server{Logger: &Logger{prefix: "[srv]"}, addr: ":80"}
s.Log("starting") // ⬅️ Server에 Log 메서드가 없는데도 호출됨
```

`Server`는 `Logger`를 *상속* 한 게 아닙니다. `Logger` 인스턴스를 *포함* 한 것이고, 컴파일러가 `s.Log`를 `s.Logger.Log`로 *자동 펼침* 한 것뿐입니다. 이것이 핵심 차이입니다: **임베딩은 syntactic sugar**, 상속처럼 *동적 디스패치 체인을 만들지 않습니다*.

---

## 😱 잘못된 이해

### Before 1: "Server는 Logger의 자식 클래스다"

```go
var l *Logger = s // 컴파일 에러!
```

상속이 아니므로 *서브타이핑이 없습니다*. `Server`는 `Logger`가 *아닙니다*. `s.Logger`로 명시적으로 꺼내야 합니다. 인터페이스 대입은 가능하지만 (`Log` 메서드를 가진 인터페이스), 그건 구조적 타이핑의 결과지 상속과 무관합니다.

### Before 2: "super를 호출하는 것과 같다"

```go
type FastLogger struct{ *Logger }
func (f *FastLogger) Log(msg string) {
    // Java라면 super.Log(msg)
    f.Logger.Log(msg) // ⬅️ 명시적 위임. super 키워드 없음
}
```

오버라이드처럼 보이지만, *동적 디스패치 체인이 없습니다*. `Logger` 타입의 다른 메서드가 내부에서 `Log`를 호출해도, 그건 항상 `Logger.Log`이지 *override된 FastLogger.Log를 부르지 않습니다*. Template Method 패턴이 동작하지 않는 이유입니다.

### Before 3: "메서드 충돌은 컴파일 에러다"

```go
type A struct{}
func (A) M() {}
type B struct{}
func (B) M() {}

type C struct{ A; B }

func main() {
    var c C
    // c.M() // ⬅️ 여기서만 에러! 컴파일은 통과
}
```

`C` 정의 자체는 **에러가 아닙니다**. `c.M()`을 *호출하려고 시도할 때* 만 "ambiguous selector"로 에러가 납니다. `c.A.M()` 또는 `c.B.M()`처럼 명시하면 컴파일됩니다. 충돌이 *지연된 에러* 라는 점이 함정입니다.

---

## ✨ 올바른 이해와 패턴

### 임베딩의 두 종류

```go
// 1. 구조체 임베딩
type Server struct {
    *Logger      // 익명 필드 = 임베딩
    addr string
}

// 2. 인터페이스 임베딩
type ReadWriter interface {
    Reader
    Writer
}
```

둘 다 *익명 필드/멤버* 라는 형태로 동일하지만, 의미가 다릅니다:
- 구조체 임베딩: 필드 + 메서드 *승격*
- 인터페이스 임베딩: 메서드 집합 *합집합*

### 메서드 승격 규칙

Go 스펙: `x.f`를 평가할 때 selector는 *얕은 깊이 우선* 으로 찾습니다.

```go
type A struct{ X int }
type B struct{ A; X string } // B 자체에 X가 있음

b := B{}
b.X = "hi" // string. 같은 이름은 가장 얕은 깊이가 이김
b.A.X = 1  // 안쪽 X에 접근하려면 명시
```

깊이가 같은 두 후보가 있으면 — 위에서 본 `A.M`과 `B.M` 충돌 — *모호* 해서 에러.

### 인터페이스 만족과 임베딩

```go
type Animal interface{ Name() string }
type Dog struct{ name string }
func (d Dog) Name() string { return d.name }

type GuideDog struct{ Dog } // 임베딩

var a Animal = GuideDog{Dog{"Rex"}} // OK
```

`GuideDog`는 `Name()` 메서드를 *직접* 가지지 않지만, 승격된 메서드 덕분에 `Animal` 인터페이스를 만족합니다. 컴파일러가 `GuideDog`의 메서드 집합에 `Name`을 자동 추가한 것입니다.

### 유용한 패턴: 인터페이스 충족용 임베딩

```go
type Closer struct{}
func (Closer) Close() error { return nil }

type ReadOnlyConn struct {
    *net.TCPConn
    Closer // Close 메서드를 덮어씀
}
```

원래 `*net.TCPConn`의 `Close`를 *얕은 우선순위* 로 덮어쓰는 패턴입니다. 부분적 인터페이스 만족이 필요할 때 유용합니다.

---

## 🔬 내부 동작 원리

### 메서드 승격은 컴파일러가 *래퍼 함수* 를 생성한다

```go
type Inner struct{}
func (i *Inner) M() { /* ... */ }

type Outer struct{ *Inner }
```

컴파일러는 *암묵적으로* 다음과 같은 메서드를 생성합니다:

```go
// 컴파일러 생성 (개념적)
func (o *Outer) M() {
    o.Inner.M()
}
```

이 래퍼는 *실제로 코드를 생성* 합니다. `go tool compile -S`로 보면 `"".(*Outer).M`이라는 *심볼* 이 존재합니다. 동적 디스패치가 아니라 **정적 위임 함수가 생성** 되는 것이 핵심입니다.

### itab 관점에서의 임베딩

`Outer`를 인터페이스에 박싱하면, `itab.fun[]`에는 *Outer의 메서드 테이블* 이 들어갑니다. 그 안에 `M`의 함수 포인터는 위에서 생성된 래퍼를 가리킵니다:

```
itab(SomeIface, *Outer):
  inter: *interfacetype(SomeIface)
  _type: *Outer
  fun[0]: → "".(*Outer).M   (래퍼)
              └→ Inner.M    (실제 구현)
```

즉, 인터페이스 호출 1회는 *두 번의 함수 호출* 이 됩니다 (래퍼 + 실제). 단, 래퍼는 거의 항상 인라이닝됩니다.

### 인터페이스 임베딩 — 메서드 집합 합산

```go
type Reader interface { Read([]byte) (int, error) }
type Writer interface { Write([]byte) (int, error) }
type ReadWriter interface { Reader; Writer }
```

컴파일러는 `ReadWriter`의 `interfacetype.mhdr`를 *Reader.mhdr + Writer.mhdr* 의 합집합으로 빌드합니다 (이름순 정렬). 즉, 런타임 표현은 *처음부터 메서드 두 개를 가진 단일 인터페이스* 처럼 보입니다. 중첩 구조가 아닙니다.

`runtime` 관점에서 `io.ReadWriter`와 *직접 두 메서드를 나열한 인터페이스* 는 구분되지 않습니다.

### 모호성 해결 알고리즘

Go 스펙의 *selector resolution*:

1. 깊이 0(자기 자신) 후보를 모두 찾는다
2. 비어 있으면 깊이 1로 확장
3. 깊이 d에서 후보가 여러 개면 *ambiguous* 에러
4. 후보가 정확히 하나면 그것을 선택

깊이가 다르면 *얕은 쪽이 무조건 이깁니다*. 그래서 위에서 본 `Closer` 임베딩 패턴이 동작합니다.

```go
type A struct{}
func (A) M() string { return "A" }

type B struct{ A }
func (B) M() string { return "B" } // 깊이 0 ⬅️ 승

var b B
b.M() // "B"
b.A.M() // "A" — 명시적
```

---

## 💻 실험으로 확인하기

### 1. 승격 래퍼가 실제로 생성되는지

```go
type Inner struct{}
func (i *Inner) M() {}

type Outer struct{ *Inner }

func main() {
    var o *Outer
    o.M()
}
```

```bash
go tool compile -S embed.go | grep "(\*Outer).M"
```

`"".(*Outer).M STEXT` 같은 심볼이 보일 것입니다. 컴파일러가 래퍼를 *실제 함수* 로 만든 증거입니다.

### 2. 인터페이스 임베딩 표현 확인

```go
type RW interface {
    io.Reader
    io.Writer
}
type RW2 interface {
    Read([]byte) (int, error)
    Write([]byte) (int, error)
}

// reflect로 메서드 집합 비교
fmt.Println(reflect.TypeOf((*RW)(nil)).Elem().NumMethod()) // 2
fmt.Println(reflect.TypeOf((*RW2)(nil)).Elem().NumMethod()) // 2
```

런타임에서 두 인터페이스는 완전히 동등합니다.

### 3. 모호성 에러를 재현

```go
type A struct{}
func (A) M() {}
type B struct{}
func (B) M() {}

type C struct{ A; B }

var c C
c.M() // ⬅️ ./prog.go:N:N: ambiguous selector c.M
```

`type C struct{ A; B }` 자체는 통과합니다. **사용 시점**에서만 에러. 라이브러리 작성자가 *나중에 같은 이름의 메서드를 추가* 하면 다운스트림이 깨지는 위험.

---

## 📊 측정

| 호출 방식 | ns/op | 설명 |
|----------|-------|------|
| `outer.M()` 직접 (인라인 가능) | 0.3 | 래퍼 + 실제가 모두 인라인 |
| `outer.M()` `//go:noinline` 적용 | 2.3 | 래퍼 호출 1회 (실제는 인라인) |
| 인터페이스 통한 `iface.M()` (임베디드) | 3.5 | itab 디스패치 + 래퍼 |
| 인터페이스 통한 `iface.M()` (직접 구현) | 3.2 | itab 디스패치만 |

핵심:
- 임베딩 자체의 비용은 **거의 0**. 컴파일러가 래퍼를 인라이닝.
- 인터페이스 + 임베딩의 비용은 *직접 구현 + 인터페이스* 와 거의 같음 (래퍼 인라인 덕분).
- 임베딩의 *디자인 비용*(모호성, 가독성, 패키지 경계)이 *런타임 비용보다 큼*.

---

## 🤔 트레이드오프

| 메커니즘 | 동적 디스패치 | 다중 상속 | super 호출 |
|---------|--------------|----------|-----------|
| **Go 임베딩** | 없음 (정적 위임) | 다중 임베딩 가능 | 명시적 (`o.Inner.M()`) |
| **Java 상속** | 있음 (vtable) | 단일 + 인터페이스 | `super.M()` |
| **C++ 상속** | virtual 함수만 | 다중 (다이아몬드 문제) | `Base::M()` |
| **Rust trait** | 없음 (정적), `dyn`은 동적 | 다중 trait | 명시적 (`Trait::m(&self)`) |
| **Python 상속** | 있음 (MRO 동적) | 다중 (C3 linearization) | `super().M()` |

Go가 의도적으로 *버린* 것:
- **Open/closed virtual override**: `Outer`에서 `Inner.M`을 *진짜* 오버라이드할 방법이 없음. 같은 이름의 새 메서드를 만들 뿐. Template Method 패턴 안 됨.
- **타입 계층의 자동 서브타이핑**: `Outer`는 `Inner`가 아님.
- **다이아몬드 해결 알고리즘**: Go는 *모호하면 그냥 에러*. 단순함.

Go가 *얻은* 것:
- 상속 체인이 없으므로 *깨지기 쉬운 base class* 문제 없음
- 다중 임베딩 자유로움 (충돌 시 컴파일 에러로만)
- 모든 메서드 호출이 *컴파일 타임에 어떤 함수인지 결정 가능* — 인라이닝, devirtualization 용이

핵심 통찰: **Go의 임베딩은 "다형성"이 아니라 "코드 재사용"의 도구다**. 다형성이 필요하면 *인터페이스를 따로 정의* 하라는 것이 Go의 설계 철학.

---

## 📌 핵심 정리

1. **임베딩 = 익명 필드 + 메서드 승격**. 상속이 아니라 *syntactic sugar*.
2. **메서드 승격은 컴파일러가 래퍼 함수를 생성**. 런타임 디스패치 체인 없음.
3. **얕은 깊이 우선** 으로 selector 해결. 같은 깊이의 충돌은 *사용 시점* 컴파일 에러.
4. **인터페이스 임베딩 = 메서드 집합 합집합**. 런타임 표현은 평탄화된 단일 인터페이스.
5. **super 호출 없음**. 임베디드 타입 안에서 외부의 오버라이드 메서드를 부를 수 없음 — Template Method 패턴 불가.
6. **인라이닝이 잘 됨**. 래퍼는 정적 함수라 컴파일러가 보통 인라인. 런타임 비용 거의 0.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 출력은?

```go
type Animal struct{}
func (a *Animal) Speak() string { return "..." }
func (a *Animal) Greet() string { return a.Speak() }

type Dog struct{ *Animal }
func (d *Dog) Speak() string { return "Woof" }

func main() {
    d := &Dog{Animal: &Animal{}}
    fmt.Println(d.Greet())
}
```

<details>
<summary>💡 해설</summary>

**`"..."`** 입니다. `d.Greet()`는 승격된 `Animal.Greet`을 호출하는데, 그 함수 안의 `a.Speak()`에서 `a`는 *Animal 타입* 입니다. Dog의 Speak를 부르지 않습니다.

이것이 *상속이 아닌 임베딩의 핵심 차이* 입니다. Java라면 `super.Greet()`이 dynamic dispatch로 `Dog.Speak`을 불렀겠지만, Go는 *정적 위임* 이라 `Animal.Speak`만 보입니다.

해결책: `Greet`을 인터페이스 메서드로 만들고, 인터페이스를 받아 호출하도록 구조를 바꿔야 함. Template Method 패턴은 임베딩으로 구현 불가.

</details>

**Q2.** 다음 코드에서 메모리 레이아웃은?

```go
type A struct{ x int64 }
type B struct{ y int32 }
type C struct{ A; B; z int8 }

fmt.Println(unsafe.Sizeof(C{}))
```

<details>
<summary>💡 해설</summary>

`24` (amd64). 임베딩은 *필드 펼침* 이므로 `C`는 `{x int64, y int32, z int8}`과 동일한 레이아웃 + 정렬 패딩.

- `x`: 0-8
- `y`: 8-12
- `z`: 12-13
- 패딩: 13-24 (8바이트 정렬)

총 24바이트. 임베딩의 *비용은 0*. 별도의 헤더, 가상 테이블 포인터 같은 것이 *없습니다*. 객체 자체에 어떤 임베딩 메타데이터도 추가되지 않습니다. C++와의 큰 차이.

</details>

**Q3.** `type X struct{ sync.Mutex }`는 흔한 패턴이다. 위험은?

<details>
<summary>💡 해설</summary>

`Mutex`가 *공개 메서드* 인 `Lock()`, `Unlock()`을 가지므로, `X`의 외부 사용자도 `x.Lock()`을 마음대로 호출할 수 있습니다. 캡슐화가 깨집니다.

또 다른 위험:
- `X`를 값으로 복사하면 *Mutex가 복사* 되어 동기화 깨짐 (`go vet`이 잡지만)
- `X`가 *exported* 라면 외부 코드가 `x.Mutex.Lock()`처럼 *우회* 할 수도 있음
- JSON 마샬링 시 `Mutex` 필드의 상태가 직렬화 시도됨 (실제로는 빈 구조체라 무해하지만 의미 불명)

권장 패턴: `type X struct { mu sync.Mutex }` (소문자, 임베딩 아님). 메서드 승격을 잃지만 캡슐화를 얻습니다. Go 표준 라이브러리 자체가 거의 항상 이 패턴을 씁니다.

</details>

---

<div align="center">

**[⬅️ 이전: 타입 단언 · 타입 스위치](./02-type-assertion.md)** | **[다음: 제네릭 (1.18+) ➡️](./04-generics.md)**

</div>
