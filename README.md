<div align="center">

# 🐹 Go Deep Dive

**"고루틴을 띄우는 것은 runtime.newproc 한 줄 — 그것을 OS 스레드 위에 다중화하는 GMP 스케줄러는 다르다"**

<br/>

> *"고루틴을 띄우는 것과, 런타임 스케줄러가 그것을 OS 스레드 위에 어떻게 다중화하는지 아는 것은 다르다"*

M:N 스케줄러(GMP)와 워크 스틸링, 채널 hchan의 락·큐 구조, 삼색 표시·쓰기 배리어로 STW를 1ms 미만으로 줄인 동시 GC,
escape 분석과 인터페이스 itab까지 — **왜 이렇게 동작하는가** 라는 질문으로 Go 런타임의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Go](https://img.shields.io/badge/Go-1.22%2B-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![Runtime](https://img.shields.io/badge/Runtime-GMP_Scheduler-00ADD8?style=flat-square&logo=go&logoColor=white)](https://github.com/golang/go/tree/master/src/runtime)
[![GC](https://img.shields.io/badge/GC-Concurrent_Tri--color-FF6B35?style=flat-square)](https://go.dev/doc/gc-guide)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Go 자료는 넘쳐납니다. 하지만 대부분은 **"어떻게 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "고루틴은 가벼운 스레드입니다" | 2KB 시작 스택과 GMP의 M:N 다중화가 수만 고루틴을 가능하게 하는 구조, `GODEBUG=schedtrace`로 P/M/G 상태를 *직접 본다* |
| "채널로 메모리를 공유하지 말고 통신하라" | `hchan` 구조체의 버퍼·sendq·recvq, 송수신이 큐와 락으로 어떻게 동작하는지 런타임 소스로 추적 |
| "Go GC는 빠릅니다" | 삼색 표시(white/grey/black)와 쓰기 배리어가 동시 표시의 정확성을 보장하는 방식, STW가 1ms 미만인 비결 |
| "`GOMAXPROCS`만큼 병렬 실행됩니다" | P가 논리 프로세서로서 워커 M에 붙는 방식, 시스템콜 블로킹 시 P가 다른 M에 옮겨가고 netpoller가 깨우는 흐름 |
| "인터페이스를 쓰면 됩니다" | `(type, value)` 2-워드 표현, itab 캐시 동적 디스패치 비용, *nil 인터페이스 함정*의 정확한 정체 |
| "escape 분석이 알아서 합니다" | `-gcflags='-m'`로 컴파일러의 스택/힙 결정을 직접 확인, 할당이 escape하는 *진짜 패턴* |
| "한가한 P가 일을 훔칩니다" | 워크 스틸링의 큐 구조와 절반 훔치기, 부하 분산이 사실상 latency를 줄이는 메커니즘 |
| 이론 나열 | 실행 가능한 코드 + `GODEBUG=schedtrace/gctrace` + `pprof` 플레임그래프 + **수만 고루틴 메모리·STW 실측** |

> **선행 학습 권장**: [Computer Architecture Deep Dive](https://github.com/dev-book-lab/computer-architecture-deep-dive) — 스택·캐시·원자연산의 토대. [Linux for Backend Deep Dive](https://github.com/dev-book-lab/linux-for-backend-deep-dive) — 스레드·스케줄링·epoll이 GMP의 기반입니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Language Basics](https://img.shields.io/badge/🔹_Ch1-Go가_푸는_문제-00ADD8?style=for-the-badge&logo=go&logoColor=white)](./language-philosophy-and-basics/01-what-go-solves.md)
[![Goroutine](https://img.shields.io/badge/🔹_Ch2-고루틴이란-00ADD8?style=for-the-badge&logo=go&logoColor=white)](./goroutine-and-scheduler/01-what-is-goroutine.md)
[![Channel](https://img.shields.io/badge/🔹_Ch3-채널_내부-FF6B35?style=for-the-badge)](./channels-and-concurrency/01-hchan-internals.md)
[![Memory & GC](https://img.shields.io/badge/🔹_Ch4-메모리_모델-00C896?style=for-the-badge)](./memory-model-and-gc/01-go-memory-model.md)
[![Interface](https://img.shields.io/badge/🔹_Ch5-인터페이스_itab-0052CC?style=for-the-badge)](./type-system-and-interfaces/01-interface-dispatch.md)
[![Runtime](https://img.shields.io/badge/🔹_Ch6-escape_분석-F7B500?style=for-the-badge)](./runtime-and-performance/01-escape-analysis.md)
[![Stdlib](https://img.shields.io/badge/🔹_Ch7-net%2Fhttp_내부-DC143C?style=for-the-badge)](./stdlib-internals/01-net-http-server.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: Go의 설계 철학과 기본

> **핵심 질문:** Go는 *의도적으로 무엇을 뺐는가*, 그리고 그 결과 어떤 함정을 남겼는가?

<details>
<summary><b>설계 철학, 값·포인터, 슬라이스/맵/인터페이스 내부 표현까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Go가 푸는 문제](./language-philosophy-and-basics/01-what-go-solves.md) | 단순함·빠른 컴파일·동시성이라는 세 가지 목표, 의도적으로 *뺀* 기능들(예외·상속·제네릭의 늦은 도입)이 만든 트레이드오프 |
| [02. 값·포인터·메모리](./language-philosophy-and-basics/02-values-pointers-memory.md) | 값 타입 기본 의미, 포인터의 명시성, 스택 vs 힙을 *escape 분석*이 결정하는 규칙 |
| [03. 슬라이스 내부](./language-philosophy-and-basics/03-slice-internals.md) | `ptr/len/cap` 3-워드 헤더, `append`의 재할당 정책과 capacity 두 배 성장, *공유 슬라이스 함정* |
| [04. map 내부](./language-philosophy-and-basics/04-map-internals.md) | 해시 버킷과 점진적 grow, 순회가 *무작위인 이유*, map이 동시성 안전이 아닌 까닭 |
| [05. 인터페이스 표현](./language-philosophy-and-basics/05-interface-representation.md) | `(type, value)` 2-워드 표현과 `itab`, *nil 인터페이스 vs nil 포인터* 함정의 정확한 원리 |

</details>

<br/>

### 🔹 Chapter 2: 고루틴과 스케줄러

> **핵심 질문:** 수만 고루틴이 가능하고, 시스템콜 블로킹에도 코어가 놀지 않는 메커니즘은 무엇인가?

<details>
<summary><b>GMP 모델, 협력적+선점적 스케줄링, 워크 스틸링, netpoller, 스택 관리까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 고루틴이란](./goroutine-and-scheduler/01-what-is-goroutine.md) | OS 스레드가 아닌 *런타임 관리 실행 단위*, 2KB 시작 스택, 수만 개가 가능한 메모리 모델 |
| [02. GMP 모델](./goroutine-and-scheduler/02-gmp-model.md) | G(고루틴)/M(OS 스레드)/P(논리 프로세서)의 관계, `GOMAXPROCS`가 결정하는 *병렬도*와 동시성의 차이 |
| [03. 스케줄링 — 협력적+선점적](./goroutine-and-scheduler/03-scheduling.md) | 함수 호출 prologue의 스케줄 체크, *비동기 선점*(1.14+) 도입 배경, P의 로컬 런큐 구조 |
| [04. 워크 스틸링](./goroutine-and-scheduler/04-work-stealing.md) | 한가한 P가 바쁜 P의 큐 *절반을 훔치는* 알고리즘, 글로벌 큐와 부하 분산이 latency에 미치는 영향 |
| [05. 시스템콜과 블로킹](./goroutine-and-scheduler/05-syscall-and-blocking.md) | 블로킹 syscall 시 *P를 떼어내는* handoff, `netpoller`가 epoll/kqueue 위에서 고루틴을 깨우는 방식 |
| [06. 스택 관리](./goroutine-and-scheduler/06-stack-management.md) | 분할 스택 → *연속 스택*으로의 변화, 함수 prologue의 stack growth check, 스택 grow/shrink 메커니즘 |

</details>

<br/>

### 🔹 Chapter 3: 채널과 동시성 패턴

> **핵심 질문:** "메모리를 공유하지 말고 통신하라"가 런타임에서 어떻게 *락 + 큐*로 구현되는가?

<details>
<summary><b>hchan 구조, 버퍼드/언버퍼드, select, 동시성 패턴, context까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 채널 내부 — hchan](./channels-and-concurrency/01-hchan-internals.md) | `hchan` 구조체(버퍼·sendq·recvq·lock), 송수신이 *직접 전달 또는 큐 + 대기*로 분기되는 방식 |
| [02. 버퍼드 vs 언버퍼드](./channels-and-concurrency/02-buffered-vs-unbuffered.md) | 동기/비동기 의미, *랑데부*의 정확한 정의, 블로킹 조건과 데드락이 만들어지는 패턴 |
| [03. select 동작](./channels-and-concurrency/03-select-mechanics.md) | 여러 채널 동시 대기, *무작위 선택*의 공정성 보장, `default` 절과 fast path 구현 원리 |
| [04. 동시성 패턴](./channels-and-concurrency/04-concurrency-patterns.md) | 파이프라인·팬아웃/팬인·worker pool을 *채널로* 구현, done 채널·취소 신호 패턴 |
| [05. context와 취소](./channels-and-concurrency/05-context-and-cancellation.md) | `context.Context`의 트리 구조, 취소·타임아웃·deadline 전파, *고루틴 누수 방지*의 책임 분담 |
| [06. 동기화 프리미티브](./channels-and-concurrency/06-sync-primitives.md) | `sync.Mutex`/`WaitGroup`/`Once`의 내부, 언제 채널 대신 락을 쓰는가 — *"통신으로 공유" vs 현실* |

</details>

<br/>

### 🔹 Chapter 4: 메모리 모델과 GC

> **핵심 질문:** 동시 표시-쓸기 GC가 어떻게 STW를 1ms 미만으로 줄이는가?

<details>
<summary><b>happens-before, 삼색 표시, 쓰기 배리어, GC 튜닝까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Go 메모리 모델](./memory-model-and-gc/01-go-memory-model.md) | `happens-before` 정의, 채널·락이 주는 *동기화 보장*, 데이터 레이스가 정의되는 정확한 조건 |
| [02. 레이스 디텍터](./memory-model-and-gc/02-race-detector.md) | `-race`가 런타임에 *섀도우 메모리*로 접근을 추적하는 원리, 한계와 거짓 음성 시나리오 |
| [03. GC 개요](./memory-model-and-gc/03-gc-overview.md) | 동시 표시-쓸기(concurrent mark-sweep)의 전체 흐름, *세대 없는 GC*를 택한 이유와 그 대가 |
| [04. 삼색 표시](./memory-model-and-gc/04-tri-color-marking.md) | white/grey/black 분류, 동시 표시 중 변이가 만들 수 있는 *불변식 위배*의 정체 |
| [05. 쓰기 배리어](./memory-model-and-gc/05-write-barrier.md) | 삽입/삭제 배리어의 역할, *Dijkstra-style + Yuasa-style 하이브리드*가 짧은 STW를 가능하게 하는 메커니즘 |
| [06. GC 튜닝과 관찰](./memory-model-and-gc/06-gc-tuning.md) | `GOGC`·`GOMEMLIMIT`의 의미, `GODEBUG=gctrace=1`로 사이클·STW·힙 크기 *직접 측정* |

</details>

<br/>

### 🔹 Chapter 5: 타입 시스템과 인터페이스

> **핵심 질문:** Go의 타입 시스템은 동적 디스패치 비용을 어떻게 표현하는가?

<details>
<summary><b>인터페이스 디스패치, 타입 단언, 임베딩, 제네릭, 에러까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 인터페이스 동적 디스패치](./type-system-and-interfaces/01-interface-dispatch.md) | `itab`(인터페이스 테이블)의 구조, *메서드 조회*가 캐시되는 방식, 정적 타입 vs 동적 타입의 분리 |
| [02. 타입 단언 · 타입 스위치](./type-system-and-interfaces/02-type-assertion.md) | 런타임 타입 검사 비용, `comma-ok` 형식의 안전성, *type switch*의 컴파일 결과 |
| [03. 임베딩](./type-system-and-interfaces/03-embedding.md) | 상속이 아닌 *구성*, 메서드 승격의 규칙, 인터페이스 임베딩으로 작은 인터페이스를 합성하는 패턴 |
| [04. 제네릭 (1.18+)](./type-system-and-interfaces/04-generics.md) | 타입 파라미터와 제약(constraints), *GC shape stenciling* 구현 방식, 인터페이스 디스패치와의 비용 비교 |
| [05. 에러 처리](./type-system-and-interfaces/05-error-handling.md) | `error` 인터페이스의 단순함, `errors.Is`/`As`로 래핑 풀기, *panic/recover*의 동작과 비용 |

</details>

<br/>

### 🔹 Chapter 6: 런타임과 성능

> **핵심 질문:** 컴파일러가 만드는 코드를 *직접 읽고* 성능 함정을 잡으려면?

<details>
<summary><b>escape 분석, 인라이닝, pprof, 어셈블리, 성능 함정까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. escape 분석](./runtime-and-performance/01-escape-analysis.md) | 컴파일러가 스택/힙을 결정하는 규칙, `-gcflags='-m -m'`로 *결정 이유* 확인, 할당 줄이는 패턴 |
| [02. 인라이닝](./runtime-and-performance/02-inlining.md) | 인라인 조건과 비용 모델(budget), `//go:inline` 힌트, *인라인이 막히는* 패턴과 우회 |
| [03. pprof 프로파일링](./runtime-and-performance/03-pprof-profiling.md) | CPU·힙·고루틴·블록·뮤텍스 프로파일, 플레임 그래프로 *병목 특정*, `runtime/pprof` API |
| [04. 어셈블리 관찰](./runtime-and-performance/04-assembly-inspection.md) | `go tool compile -S`로 생성 코드 보기, *바운드 체크 제거*, `//go:noescape` 같은 디렉티브의 의미 |
| [05. 흔한 성능 함정](./runtime-and-performance/05-common-perf-traps.md) | 다섯 가지 함정을 한 자리에 — *인터페이스 박싱*, 슬라이스 재할당과 grow 곡선, 고루틴 누수 측정, defer 비용 변화(1.14+), *string ↔ []byte* 변환 |

</details>

<br/>

### 🔹 Chapter 7: 표준 라이브러리 내부

> **핵심 질문:** Go의 핵심 라이브러리는 *런타임 위에서* 어떻게 동시성을 만들어내는가?

<details>
<summary><b>net/http, sync.Pool, time, io, 종합 사례까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. net/http 서버 내부](./stdlib-internals/01-net-http-server.md) | *연결당 고루틴* 모델, `netpoller`와 epoll 통합, 동시성 처리의 핵심 코드 경로 |
| [02. sync.Pool](./stdlib-internals/02-sync-pool.md) | 객체 재사용으로 *할당 줄이기*, GC와의 상호작용, P별 로컬 풀이 락 경합을 줄이는 메커니즘 |
| [03. time과 타이머](./stdlib-internals/03-time-and-timers.md) | 타이머 *힙* 구조, 런타임 타이머 관리(1.14+ 분산 힙), `time.After` 사용 시 주의점 |
| [04. io 인터페이스 설계](./stdlib-internals/04-io-interfaces.md) | `Reader`/`Writer` 조합으로 만들어지는 *파이프라인*, 작은 인터페이스 철학의 실증 |
| [05. 종합 — 동시성 서버 한 바퀴](./stdlib-internals/05-concurrent-server-walkthrough.md) | 간단한 동시성 서버를 짜고 `pprof`·`schedtrace`·`gctrace`로 *전 구간 관찰* |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "고루틴이 OS 스레드 위에서 어떻게 다중화되는가" 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — GMP와 스케줄링**
```
Ch2-01  고루틴이란
Ch2-02  GMP 모델
Ch2-03  스케줄링 — 협력적+선점적
Ch2-04  워크 스틸링
```

**Week 2 — 시스템콜·스택·메모리 모델**
```
Ch2-05  시스템콜과 블로킹 (netpoller)
Ch2-06  스택 관리
Ch4-01  Go 메모리 모델
Ch3-01  채널 내부 — hchan
```

</details>

<details>
<summary><b>🔵 Go 내부를 원리로 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 설계 철학과 기본
Week 2  Chapter 2 전체 — 고루틴과 스케줄러
Week 3  Chapter 3 전체 — 채널과 동시성 패턴
Week 4  Chapter 4 전체 — 메모리 모델과 GC
Week 5  Chapter 5 전체 — 타입 시스템과 인터페이스
Week 6  Chapter 6 전체 — 런타임과 성능
Week 7  Chapter 7 전체 — 표준 라이브러리 내부
```

</details>

<details>
<summary><b>🔴 GC 튜닝과 성능 분석이 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (gctrace·pprof를 손으로 돌리며 진행)

Step 1  Ch1-02     값·포인터·메모리
Step 2  Ch6-01     escape 분석 — 할당이 어디서 발생하는가
Step 3  Ch4-03     GC 개요
Step 4  Ch4-04~05  삼색 표시와 쓰기 배리어
Step 5  Ch4-06     GC 튜닝과 관찰 (GOGC, GOMEMLIMIT)
Step 6  Ch6-03     pprof 프로파일링
Step 7  Ch7-02     sync.Pool — 할당 압력 줄이기
Step 8  Ch6-05     흔한 성능 함정

각 문서의 "📊 측정" 섹션에서 STW·힙 크기·할당량 비교를 확인하세요.
```

</details>

<details>
<summary><b>🟡 도구 한 바퀴 — 컴파일러·런타임을 직접 들여다보고 싶다 (1주 집중 코스)</b></summary>

<br/>

```
이 코스는 "원리"보다 "도구 사용"에 집중. 각 단계마다 직접 손으로 돌려본다.

Day 1  Ch6-01     escape 분석 — go build -gcflags='-m -m' 읽기
Day 2  Ch6-02     인라이닝 — budget 모델과 //go:inline 디렉티브
Day 3  Ch6-03     pprof — CPU·heap·goroutine·block·mutex 5종 프로파일
Day 4  Ch6-04     어셈블리 관찰 — go tool compile -S, BCE 확인
Day 5  Ch4-06     GC 튜닝 — GODEBUG=gctrace=1 출력 한 줄씩 해석
Day 6  Ch2-03~04  스케줄러 관찰 — GODEBUG=schedtrace=1000
Day 7  Ch7-05     종합 — 동시성 서버 한 바퀴 (7개 도구 통합)

산출물: 자신의 작은 Go 서비스에 위 도구 7종을 모두 적용한 한 페이지 분석 노트.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | `runtime` 패키지 소스 + 구조체 추적 + GMP/hchan/삼색 다이어그램 |
| 💻 **실전 실험** | 실행 가능한 코드 + `GODEBUG=schedtrace/gctrace` + `go tool compile -S` |
| 📊 **측정** | 고루틴 수 · 할당량 · STW 시간 / pprof 플레임 그래프 / Rust·Java와 비교 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker 선택. 핵심은 **`go` 툴체인 + `GODEBUG` + `pprof`** 입니다.

```dockerfile
# 선택 — Go 1 + graphviz
FROM golang:1-bookworm
RUN apt-get update && apt-get install -y graphviz   # pprof 시각화용
```

```bash
# 핵심 검증 도구 1 — 스케줄러 관찰
GODEBUG=schedtrace=1000 ./app           # 1초마다 P/M/G 상태 출력
GODEBUG=scheddetail=1,schedtrace=1000 ./app   # 각 P/M/G의 상세

# 핵심 검증 도구 2 — GC 관찰
GODEBUG=gctrace=1 ./app                 # 사이클·STW·힙 크기
GOGC=200 ./app                          # GC 빈도 조절 (기본 100)
GOMEMLIMIT=500MiB ./app                 # 소프트 메모리 상한 (1.19+)

# 핵심 검증 도구 3 — escape 분석 / 인라이닝
go build -gcflags='-m -m' ./...         # 컴파일러의 결정 출력
go build -gcflags='-m=2' ./...          # 더 상세

# 핵심 검증 도구 4 — 생성 어셈블리
go tool compile -S main.go              # 어셈블리로 보기
go tool objdump -s 'main.foo' app       # 바이너리에서 함수 디스어셈블

# 핵심 검증 도구 5 — 레이스 검출
go run -race main.go

# 핵심 검증 도구 6 — 벤치마크와 프로파일링
go test -bench=. -benchmem ./...        # ns/op · B/op · allocs/op
go test -cpuprofile cpu.prof -memprofile mem.prof -bench .
go tool pprof -http=:8080 cpu.prof      # 브라우저에서 플레임 그래프

# 핵심 검증 도구 7 — 실행 추적 (스케줄러·GC·syscall 전 구간 타임라인)
go test -trace trace.out -bench .
go tool trace trace.out                 # 브라우저 UI

# 핵심 검증 도구 8 — 런타임 통계 (코드 안에서 직접)
# import "runtime"
# var m runtime.MemStats; runtime.ReadMemStats(&m)
# → HeapAlloc, NumGC, PauseNs, GCCPUFraction 등 즉시 확인
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  computer-architecture-deep-dive  → 스택·캐시·원자연산 (GMP의 토대)
  linux-for-backend-deep-dive      → 스레드·스케줄링·epoll (netpoller의 기반)

🤝 시너지
  rust-deep-dive                   → GC 없는 동시성과의 대조 (소유권 vs GC)
  java-concurrency-deep-dive       → 가상 스레드 vs 고루틴
  kubernetes-deep-dive             → Go로 쓰여진 시스템 코드 읽기

🧬 수렴 (다른 동시성·메모리 모델과의 비교)
  concurrency-models-compared      → 고루틴+채널 = CSP 모델의 대표
  memory-management-compared       → Go GC ↔ JVM G1/ZGC ↔ Rust ownership
```

---

## 🙏 Reference

- [Go 공식 문서](https://go.dev/doc/)
- [Go 메모리 모델](https://go.dev/ref/mem)
- *The Go Programming Language* — Donovan & Kernighan
- [Go runtime 소스](https://github.com/golang/go/tree/master/src/runtime)
- [Dave Cheney 블로그](https://dave.cheney.net/)
- ["Scheduling in Go" — Bill Kennedy, Ardan Labs](https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part1.html)
- [GopherCon 발표 — 스케줄러·GC](https://www.youtube.com/c/gophercon)
- [Go GC Guide](https://go.dev/doc/gc-guide)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"고루틴을 띄우는 것과, GMP 스케줄러가 그것을 OS 스레드 위에 다중화하는 원리를 아는 것은 다르다"**

</div>
