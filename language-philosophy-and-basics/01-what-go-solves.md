# Go가 푸는 문제 — 단순함을 위해 무엇을 *뺐는가*

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Go는 "동시성 언어"라고 흔히 소개되지만, 실제로는 Google이 어떤 *조직적* 문제를 해결하려 만들었는가?
- Go가 의도적으로 *뺀* 기능 (예외, 상속, 제네릭 초기 부재, 매크로, 어노테이션)은 어떤 트레이드오프를 낳았는가?
- `if err != nil`이 장황하다는 비판은 Go의 철학과 어떻게 연결되는가? 왜 Rob Pike는 이를 "feature"라고 부르는가?
- 인터페이스 만족이 *암묵적*인 것은 왜 문제이자 동시에 장점인가? 컴파일러는 어떻게 이를 검증하는가?
- Java/C++의 거대한 빌드 시스템에 대비해 Go의 빌드가 빠른 *구조적* 이유는 무엇인가? (헤더 파일, 템플릿, 의존성 그래프)

---

## 🔍 왜 이게 존재하는가

### 문제: 구글 규모의 C++ 빌드 지옥

2007년 구글 내부에서 Go가 시작된 배경은 "동시성"보다 **빌드 시간**과 **의존성 폭발**이었다. 수천만 줄의 C++ 코드베이스에서 단 하나의 헤더 파일 수정이 수십 분의 재빌드를 유발했고, 템플릿과 매크로의 조합은 컴파일러를 느리게 만들었으며, 다중 상속과 예외 처리는 정적 분석을 어렵게 했다.

```cpp
// C++: 헤더 포함만으로 수만 줄의 전처리가 일어남
#include <iostream>   // 수천 줄
#include <vector>     // 템플릿 인스턴스화 폭발
#include <boost/...>  // 빌드 그래프 절벽

class Service : public Base, public Loggable, public Configurable {
    // 다이아몬드 상속, 가상 함수 테이블, vtable 분석...
};
```

```text
[C++ 빌드 그래프의 폭발]

  main.cpp ──┬─ a.h ──┬─ b.h ──┬─ vector ──┬─ allocator
             │        │        ├─ iterator ├─ memory
             │        └─ c.h ──┴─ string   └─ traits
             └─ d.h ─── ... (수백 단계)

  의존성 노드: O(파일 수 × 평균 포함 깊이)
  하나 수정 → 그래프 전체 재컴파일
```

Go의 설계자들(Rob Pike, Ken Thompson, Robert Griesemer)은 *언어 자체*가 빠른 빌드를 강제해야 한다고 봤다. 패키지는 **컴파일 단위**이며, 패키지의 공개 인터페이스는 *바이너리 객체에 직접 메타데이터로 저장*된다. 헤더 파일이 없다. 순환 의존이 금지된다. 사용하지 않은 임포트는 *컴파일 에러*다.

---

## 😱 잘못된 이해

### Before: "Go는 동시성을 위해 만들어졌다"

```go
// ❌ 잘못된 이해
// "Go = goroutine. 그 외엔 별로 특별할 게 없다"

// ✅ 실제:
// Go의 1차 목표는 (1) 빠른 컴파일, (2) 단순한 의존성, (3) 대규모 협업.
// 고루틴은 그 위에 얹은 *결과물*이지 출발점이 아니다.
// Rob Pike의 2012년 강연 "Go at Google" 슬라이드 4번째에
// "Go is a language for software engineering at scale"라고 명시.
```

### Before: "에러 처리가 장황한 건 설계 실수다"

```go
// ❌ 잘못된 이해
data, err := os.ReadFile("config.yaml")
if err != nil { return err }
parsed, err := yaml.Unmarshal(data)
if err != nil { return err }
// "이걸 왜 try/catch로 안 해?"

// ✅ 실제:
// Go는 "에러는 값(value)이다"라고 본다.
// 예외는 *제어 흐름을 숨긴다* — 함수 호출 어디서든 unwind 가능.
// Go는 함수 시그니처(returns (T, error))에 *모든* 실패 경로를 노출시켜
// 코드 리뷰어가 한눈에 보게 한다. 장황함은 가시성의 대가.
```

### Before: "제네릭이 없어서 못 쓰는 언어였다"

```go
// ❌ 잘못된 이해
// "1.18 이전 Go는 List<T> 같은 것도 없었다. 미완성 언어"

// ✅ 실제:
// 제네릭의 *늦은 도입(2022, 1.18)*은 의도된 신중함.
// 설계자들은 C++ 템플릿이 만든 컴파일 시간 폭발과
// Java 와일드카드의 인지 부담을 보고 "제네릭은 단순함을 깰 수 있다"고 판단.
// 13년의 사용자 피드백 끝에 *type parameter constraint* 모델을 채택.
// interface{}로 잘 살았다는 사실 자체가 "필요할 때만 추가" 철학의 증거.
```

---

## ✨ 올바른 이해와 패턴

### After: Go = "Less is exponentially more" (Rob Pike, 2012)

```text
[Go가 의도적으로 *뺀* 기능과 그 이유]

  기능              | 뺀 이유                      | 대안
  ─────────────────|─────────────────────────────|──────────────
  클래스 상속       | 다이아몬드, 깊은 계층        | 인터페이스 임베딩
  예외(try/catch)   | 숨은 제어 흐름               | error 반환값
  생성자           | 객체 초기화 마법             | 명시적 NewX() 함수
  매크로           | 가독성·디버깅 파괴          | go generate (외부 도구)
  어노테이션       | 런타임 마법                  | 구조체 태그(문자열)
  암묵적 변환       | 버그의 원천                  | 명시적 int(x)
  순환 임포트       | 빌드 그래프 복잡화           | 패키지 분리 강제
```

빠진 기능마다 **명시성**(explicitness)이라는 대가를 청구한다. 코드가 길어지지만, 코드 리뷰어가 1분 안에 함수 동작을 파악할 수 있다는 이득을 준다.

### After: 빠른 컴파일은 *언어 규칙*에서 나온다

```go
// 패키지 A가 패키지 B를 임포트하면,
// 컴파일러는 B의 *컴파일된 객체 파일*에서 export된 심볼만 읽는다.
// 이는 C++의 헤더 재전처리와 다르다.

package main // 이 파일을 컴파일하려면

import (
    "fmt"      // 표준 라이브러리는 이미 컴파일됨 (.a 파일)
    "myapp/db" // db 패키지가 한 번 컴파일되면 그 결과만 재사용
)

// 결과: 의존 패키지 수에 *선형*으로만 시간이 증가
//      C++의 *지수적* 헤더 폭발과 대조
```

---

## 🔬 내부 동작 원리 — 단순함이 어떻게 *컴파일러 결정*으로 강제되는가

### 1. 사용하지 않은 임포트와 변수는 컴파일 에러

```go
package main

import "fmt" // 사용 안 하면 → ./main.go:3:8: imported and not used: "fmt"

func main() {
    x := 10 // 사용 안 하면 → ./main.go:6:5: x declared and not used
    _ = x   // _로 받으면 의도 표시
}
```

이는 "스타일 가이드"가 아니다. **컴파일러가 빌드를 거부한다.** 이유는 (1) dead code 누적 방지, (2) 의존성 그래프 정직성 유지. 한 줄짜리 규칙이 거대 코드베이스의 위생을 강제한다.

### 2. 인터페이스 만족은 *암묵적*이지만 *컴파일 타임* 검증

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type MyFile struct{}

func (f *MyFile) Read(p []byte) (int, error) { return 0, nil }

// 어디서도 "MyFile implements Reader"를 선언하지 않음.
// 컴파일러가 메서드 셋(method set)을 비교해 자동으로 만족 여부 판정.

var r Reader = &MyFile{} // OK. 컴파일 타임 체크.
```

만족도를 *명시적으로 검증*하고 싶을 때의 관용구:

```go
// 컴파일 타임 단언 — 인터페이스 만족 안 하면 빌드 실패
var _ Reader = (*MyFile)(nil)
```

### 3. 패키지 export 규칙은 *대소문자*

```go
package user

func Login() {}     // 외부에서 user.Login() 호출 가능 (대문자 시작)
func validate() {}  // 패키지 내부에서만 호출 (소문자 시작)
```

`public`/`private` 키워드가 없다. 식별자 첫 글자가 의미를 결정한다. 컴파일러는 단순한 ASCII 검사만으로 가시성을 판정한다 — 이것이 빌드 속도에 기여한다.

### 4. defer / panic / recover — 예외의 *제한된* 대체

```go
func process() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("panic recovered: %v", r)
        }
    }()
    // ... 정상 흐름
    return nil
}
```

Go에도 panic이 있지만, "에러 처리 메커니즘이 아니라 *프로그램 버그* 표시"로 위치 지운다. recover는 함수 경계를 *반드시* 명시해야 하므로 예외의 무차별 unwind와 다르다.

---

## 💻 실험으로 확인하기

### 실험 1: 사용하지 않은 임포트의 비용

```go
// unused.go
package main

import (
    "fmt"
    "strings" // 사용 안 함
)

func main() {
    fmt.Println("hello")
}
```

```bash
go build unused.go
# ./unused.go:5:5: imported and not used: "strings"
```

C/C++/Java였다면 경고 수준이지만, Go는 빌드 자체를 거부한다.

### 실험 2: 빌드 시간 측정 — 의존성 추가의 비용

```go
// minimal.go
package main
import "fmt"
func main() { fmt.Println("hi") }
```

```bash
# 캐시 비우고 측정
go clean -cache
time go build minimal.go
# real    0m0.450s  (M1 Pro, Go 1.22)

# 두 번째 빌드 (의존 패키지 캐시됨)
time go build minimal.go
# real    0m0.080s
```

`fmt` 패키지를 *한 번도 빌드한 적이 없을 때*조차 500ms 안에 끝난다. C++ `#include <iostream>`은 보통 2~5초가 걸린다.

### 실험 3: 인터페이스 만족 컴파일 타임 단언

```go
// assert.go
package main

type Greeter interface {
    Hello() string
}

type Korean struct{}
// Hello 메서드 *없음* — 일부러 빼봄

var _ Greeter = (*Korean)(nil) // 컴파일 타임 단언
func main() {}
```

```bash
go build assert.go
# ./assert.go:11:5: cannot use (*Korean)(nil) (untyped nil constant)
#   as Greeter value: *Korean does not implement Greeter
#   (missing method Hello)
```

런타임이 아닌 *컴파일 타임*에 실패. 이것이 "암묵적 만족 + 명시적 검증" 패턴.

---

## 📊 측정

```text
환경: M1 Pro, Go 1.22.3, macOS 14

[빌드 속도 — 동일 기능 구현 시]
  Go (HTTP server, 100줄)     : 0.4s (cold) / 0.08s (warm)
  Rust (axum, 100줄)          : 8.2s (cold) / 0.6s (warm)
  Java (Spring Boot 최소)    : 12s (cold) / 2s (warm)
  C++ (Boost.Beast)          : 25s (cold) / 4s (warm)

[바이너리 크기]
  Go static binary           : ~8 MB  (런타임 + GC 포함)
  Rust static binary         : ~3 MB
  Java (jar + JVM)           : ~200 MB
  C++ static                 : ~5 MB

[코드 줄 수 — gRPC 마이크로서비스]
  Go (gin + gorm)            : ~300 LOC
  Java (Spring + Hibernate)  : ~800 LOC + XML
  Rust (axum + sqlx)         : ~400 LOC

장황한 에러 처리가 줄 수를 늘리지만,
프레임워크 의존성이 적어 *총합*은 오히려 짧음.
```

---

## 🤔 트레이드오프

```text
[Go의 선택 — 단순함 강제]
  ✅ 새 팀원이 1주 안에 코드 리뷰 가능
  ✅ 빌드 시간 일정 (의존성 추가에 강함)
  ✅ 표준 도구로 90% 해결 (gofmt, go test, go vet)
  ✅ 런타임 마법 적음 → 디버깅 쉬움
  ❌ 보일러플레이트 많음 (err 처리, 빈 인터페이스 캐스팅)
  ❌ 메타프로그래밍 약함 (코드 생성으로 우회)
  ❌ 표현력 한계 (functional/algebraic 부재)

[Java의 선택 — 풍부한 추상화]
  ✅ 거대한 생태계, 검증된 패턴 (DI, AOP)
  ✅ 도구·IDE 압도적
  ❌ 빌드 시간, 메모리 풋프린트 무거움
  ❌ 어노테이션 마법으로 동작 추적 어려움

[Rust의 선택 — 안전성 + 제로 코스트 추상화]
  ✅ 메모리 안전 보장 (컴파일 타임)
  ✅ GC 없는 고성능
  ❌ 학습 곡선 가파름 (borrow checker)
  ❌ 빌드 시간 길음 (모노모피제이션 폭발)

언제 무엇을 쓰나:
  Go    → 네트워크 서비스, CLI, DevOps 도구, 빠른 팀 확장
  Java  → 엔터프라이즈, 거대한 도메인 모델
  Rust  → 시스템 SW, 임베디드, 극한 성능
  C++   → 레거시, 게임 엔진, 컴파일러
```

---

## 📌 핵심 정리

```text
핵심 1 — Go는 "동시성 언어"이기 *전에* "조직 확장 언어"
  Google 규모 협업에서 빌드 시간/의존성 관리/팀 온보딩이
  코드 표현력보다 중요했다. 고루틴은 그 위의 보너스.

핵심 2 — 뺀 것이 더한 것을 만든다
  예외, 상속, 매크로의 부재는 "어쩔 수 없는 한계"가 아니라
  "단순함을 강제하는 의도된 선택". 명시성의 대가.

핵심 3 — 컴파일러가 위생을 강제
  사용 안 한 임포트/변수 = 빌드 에러,
  순환 의존 금지, export는 대소문자만으로 결정.
  *언어 규칙* 자체가 빠른 빌드와 깨끗한 코드를 만든다.

핵심 4 — error는 값(value)
  예외는 제어 흐름을 숨기지만, Go의 (T, error) 시그니처는
  모든 실패 경로를 함수 표면에 노출시킨다.

다음 문서 예고
  02 → "그래서 그 단순한 언어가 메모리는 어떻게 다루는가?"
       값/포인터/스택/힙의 명시성과 escape 분석.
       Java GC와 C 수동 할당의 *중간 지점*을 어떻게 찾았는지.
```

---

## 🤔 생각해볼 문제

**Q1.** Go에 `if err != nil`이 너무 많다는 비판에 대해, Rob Pike는 "에러를 *값*으로 다루기 때문에 함수, 변수, 로깅, 래핑 등으로 *프로그래밍 가능*하다"고 답했다. 예외(Java/Python)는 왜 "프로그래밍 가능"하지 않은가? `errors.Is`, `errors.As`, `fmt.Errorf("%w", err)`의 도입(Go 1.13)은 이 철학을 어떻게 강화하는가?

**Q2.** Go 1.18에서 제네릭이 도입되기 전, 컬렉션 라이브러리는 `interface{}` 기반이거나 코드 생성(`go generate`)으로 작성됐다. 만약 Go가 처음부터 C++ 템플릿 수준의 제네릭을 가졌다면, 컴파일 속도와 단순성 목표에 어떤 위협이 있었을까? 1.18이 채택한 "type parameter + constraint" 모델은 어떤 *컴파일 전략*(dictionary passing vs monomorphization)을 선택했는가?

**Q3.** "사용하지 않은 임포트는 컴파일 에러"라는 규칙은 거대 코드베이스에서는 자명한 이점이지만, *실험적 코드*나 *디버깅 중*에는 불편하다. 실무에서 이 규칙을 우회하는 관용구(`_ "package"`, `var _ = pkg.X`)는 어떤 시그널을 코드 리뷰어에게 보내는가? 이는 "단순함은 도구의 *기본값*이어야 한다"는 철학과 어떻게 일관되는가?

> 💡 **해설**
>
> **Q1.** 예외는 `throw`된 순간 콜 스택을 통제 불가능하게 unwind한다. 호출자는 *어디서* 어떤 예외가 발생할 수 있는지 시그니처만 보고는 알 수 없다(checked exception 예외, 그러나 Java 자신도 RuntimeException으로 우회). Go의 error는 단순한 값이므로 (a) 슬라이스에 모아 배치 보고, (b) 채널로 비동기 전송, (c) `errors.Join`으로 결합, (d) `%w`로 래핑 후 `Unwrap` 체인 검사가 가능하다. 1.13의 `errors.Is/As`는 sentinel 비교와 타입 어설션을 표준화해 "예외 계층"을 *값의 그래프*로 대체했다. 이것이 "에러는 값" 슬로건의 진짜 의미다.
>
> **Q2.** C++ 템플릿은 *모노모피제이션*(타입별 코드 복제)으로 컴파일러를 폭발시킨다. `vector<int>`와 `vector<string>`이 별개 바이너리 코드를 생성하고, 헤더에 모든 정의가 들어가야 해서 빌드 그래프가 비대해진다. Go 1.18은 **GC shape stenciling**이라는 하이브리드 전략을 택했다: 포인터/스칼라처럼 *GC가 다뤄야 하는 모양*이 같은 타입은 단일 함수 인스턴스를 공유하고, dictionary로 타입 정보를 런타임 전달한다. 결과적으로 바이너리 크기와 컴파일 시간 폭발을 막으면서 어느 정도의 런타임 비용을 수용했다. "단순함을 깨지 않는 제네릭"이 13년이 걸린 이유다.
>
> **Q3.** `_ "image/png"`(부수 효과 임포트 — `init()`만 실행)와 `var _ = pkg.X`는 둘 다 *명시적인 의도 표시*다. 컴파일러는 단순한 규칙만 강제하고, "예외적 의도"는 개발자가 표면에 드러내도록 강제한다. 이는 "default를 엄격하게, 우회는 가시적으로" 철학의 일관된 적용이다. 디버깅 중의 불편함은 의도된 마찰(productive friction) — 영구 코드와 임시 코드를 구분하는 시그널 역할도 한다. 이는 ESLint/RuboCop처럼 *외부 도구*에 위임한 다른 언어들과 대조된다.

---

<div align="center">

**[다음: 값·포인터·메모리 ➡️](./02-values-pointers-memory.md)**

</div>
