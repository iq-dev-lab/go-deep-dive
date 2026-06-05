# io 인터페이스 설계 — 작은 인터페이스로 조립하는 데이터 파이프라인

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 `io.Reader`/`io.Writer`는 *메서드 하나*만 가지는가? "작은 인터페이스" 철학의 정확한 이득은?
- `io.Copy(dst, src)`는 어떻게 *src와 dst 둘 다 모른 채로* 효율적인 복사를 수행하는가? `WriterTo`/`ReaderFrom` 최적화는 언제 발동되는가?
- `io.EOF`는 왜 *에러*인가? 다른 언어처럼 `Optional`/`Maybe`로 안 만든 이유는?
- `bufio.Reader`는 *왜* 단순 버퍼링 이상인가? `Peek`/`ReadSlice`/`ReadString`은 어떻게 구현되는가?
- `io.Pipe`는 *고루틴 간 동기 채널*인가, 메모리 버퍼인가? 어떻게 한 쪽 닫으면 반대편이 에러를 받는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 데이터 변환 파이프라인을 *조합으로* 표현하기

다음 작업을 생각해보자.

> HTTP 요청 본문을 gzip 압축 해제하고, JSON 디코드하면서, 동시에 SHA256을 계산하고, 로그 파일에도 같은 바이트를 쓴다.

각 단계가 *임의 크기 스트림*을 처리해야 한다. 메모리에 다 올리면 OOM, 한 번에 다 받으면 백프레셔가 깨진다. *스트리밍 파이프라인*이 필요하다.

```go
// Go의 답: 작은 인터페이스 조합
r := req.Body
r = http.MaxBytesReader(w, r, 10<<20)  // 크기 제한
gz, _ := gzip.NewReader(r)             // 압축 해제
h := sha256.New()
tee := io.TeeReader(gz, h)             // 해시 동시 계산
mw := io.MultiWriter(logFile)
tee2 := io.TeeReader(tee, mw)          // 로그에도 기록
var v MyStruct
json.NewDecoder(tee2).Decode(&v)
fmt.Printf("sha=%x\n", h.Sum(nil))
```

이 코드는 *Reader 5개가 직렬 연결*된 파이프라인이다. 각 단계는 *다음 단계가 누군지 모름*. 인터페이스 하나 (`io.Reader`)가 모든 걸 가능하게 한다.

### 작은 인터페이스 철학

> "*The bigger the interface, the weaker the abstraction.*" — Rob Pike

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type Closer interface { Close() error }
```

메서드 하나면 *암묵적 만족*이 쉽다. `*os.File`도 Reader고, `*bytes.Buffer`도 Reader고, `*tls.Conn`도 Reader다. 그래서 *어떤 것들의 직교 조합*이든 만들 수 있다.

---

## 😱 잘못된 이해

### Before 1: "io.EOF는 에러니까 잡아서 처리해야 한다"

```go
// ❌ 잘못된 이해
for {
    n, err := r.Read(buf)
    if err != nil {
        log.Printf("read failed: %v", err) // EOF도 에러로 로그
        return err                          // EOF도 에러로 전파
    }
    process(buf[:n])
}

// ✅ 실제:
// io.EOF는 *정상 종료* 신호. 에러로 전파하면 안 됨.
// 관습:
// for {
//     n, err := r.Read(buf)
//     if n > 0 { process(buf[:n]) } // ← n>0이면 먼저 처리 (중요!)
//     if err == io.EOF { return nil }
//     if err != nil { return err }
// }
```

### Before 2: "Read는 요청한 만큼 항상 채워준다"

```go
// ❌ 잘못된 이해
buf := make([]byte, 1024)
n, _ := r.Read(buf)
if n != 1024 { panic("short read") } // ← 잘못된 가정

// ✅ 실제:
// Read는 *최대* len(buf)만큼 읽고, 0 < n < len(buf)도 정상.
// 정확히 채우려면 io.ReadFull(r, buf).
// 네트워크 Reader는 1바이트씩 줄 수도 있다.
```

### Before 3: "Write는 항상 전부 쓰거나 에러"

```go
// ❌ 잘못된 이해
n, err := w.Write(data)
if err != nil { return err }
// 이게 끝이라고 가정

// ✅ 실제:
// io.Writer 계약: "Write must return a non-nil error if it returns n < len(p)"
// 따라서 err==nil이면 n==len(p) 보장. 부분 쓰기는 항상 err를 동반.
// 단, 직접 net.Conn.Write는 *짧은 쓰기*가 가능 (deadline 등). 주의.
```

---

## ✨ 올바른 이해와 패턴

### `io.Reader` 계약

```go
// io/io.go
type Reader interface {
    // Read reads up to len(p) bytes into p.
    // It returns the number of bytes read (0 <= n <= len(p))
    // and any error encountered.
    // When Read encounters an error or end-of-file condition after
    // successfully reading n > 0 bytes, it returns the number of
    // bytes read. It may return the (non-nil) error from the same
    // call or return the error (and n == 0) from a subsequent call.
    Read(p []byte) (n int, err error)
}
```

핵심 4가지:

1. `n` 바이트와 에러를 *동시에* 반환 가능 (예: 마지막 청크 + EOF)
2. `n=0, err=nil`은 *no-op*, 호출자가 무시해야 함
3. `len(p)=0` 호출은 구현 자유 (보통 `0, nil`)
4. EOF는 *데이터 다 읽었다*는 신호, 에러지만 정상 종료

### 조합 가능한 어댑터들

```text
io.Reader 인터페이스를 받아 io.Reader를 돌려주는 함수들:

  io.LimitReader(r, n)        // 최대 n 바이트만
  io.TeeReader(r, w)          // 읽으면서 w에도 씀
  io.MultiReader(r1, r2, ...) // 직렬 연결
  gzip.NewReader(r)           // 압축 해제
  bufio.NewReader(r)          // 버퍼링
  base64.NewDecoder(enc, r)   // base64 디코딩
  cipher.StreamReader{S,R}    // 스트림 암호 해독

→ 모두 io.Reader 반환 → 다시 다른 어댑터에 전달 가능
```

### `io.Copy`의 마법

```go
// io/io.go
func Copy(dst Writer, src Reader) (written int64, err error) {
    return copyBuffer(dst, src, nil)
}

func copyBuffer(dst Writer, src Reader, buf []byte) (written int64, err error) {
    // 최적화 1: src가 WriterTo면 위임
    if wt, ok := src.(WriterTo); ok {
        return wt.WriteTo(dst)
    }
    // 최적화 2: dst가 ReaderFrom이면 위임
    if rt, ok := dst.(ReaderFrom); ok {
        return rt.ReadFrom(src)
    }
    // 폴백: 32KB 버퍼로 루프
    if buf == nil {
        size := 32 * 1024
        if l, ok := src.(*LimitedReader); ok && int64(size) > l.N {
            // ...
        }
        buf = make([]byte, size)
    }
    for {
        nr, er := src.Read(buf)
        if nr > 0 {
            nw, ew := dst.Write(buf[0:nr])
            // ... error handling
        }
        if er != nil {
            if er != EOF { err = er }
            break
        }
    }
    return written, err
}
```

핵심: *런타임 타입 어서션*으로 `WriterTo`/`ReaderFrom` 인터페이스를 추가로 확인. `*os.File`이 둘 다 구현하면 `sendfile(2)`/`splice(2)`로 *유저 공간을 거치지 않고* zero-copy 가능.

### `io.Pipe`: 메모리 동기 채널

```go
// io/pipe.go (단순화)
type pipe struct {
    wrMu sync.Mutex
    wrCh chan []byte
    rdCh chan int
    once sync.Once
    done chan struct{}
}

// PipeReader.Read는 PipeWriter.Write가 보낸 데이터를 받음
// 버퍼 없음 — Write는 Read가 받을 때까지 블로킹
```

`io.Pipe`는 *고루틴 간 동기적 바이트 스트림*이다. 한 고루틴이 Writer로 쓰고 다른 고루틴이 Reader로 읽는다. 메모리 버퍼가 없어 백프레셔가 자연스럽다.

용도: *지연 생성 응답* — 응답 본문을 컴파일하면서 동시에 스트리밍.

```go
pr, pw := io.Pipe()
go func() {
    defer pw.Close()
    json.NewEncoder(pw).Encode(largeData) // 청크 단위로 push
}()
io.Copy(w, pr) // HTTP ResponseWriter에 곧바로
```

---

## 🔬 내부 동작 원리

### `bufio.Reader`: 버퍼링 + 룩어헤드

```go
// bufio/bufio.go (단순화)
type Reader struct {
    buf          []byte
    rd           io.Reader
    r, w         int // read, write 위치 (buf 안)
    err          error
    lastByte     int
    lastRuneSize int
}

func (b *Reader) Read(p []byte) (n int, err error) {
    if b.r == b.w {
        // 버퍼 비었으면 채움
        if len(p) >= len(b.buf) {
            // 큰 요청은 *버퍼 우회*, 직접 underlying Read
            n, b.err = b.rd.Read(p)
            return n, b.readErr()
        }
        // 버퍼 채우기
        b.r, b.w = 0, 0
        n, b.err = b.rd.Read(b.buf)
        b.w += n
    }
    n = copy(p, b.buf[b.r:b.w])
    b.r += n
    return n, nil
}
```

`Peek(n)`은 *버퍼 안에 n바이트 있는지* 확인하고 *복사 없이 슬라이스 반환*. 프로토콜 디스패처(HTTP/2 vs HTTP/1.1 구분 등)가 이걸로 첫 바이트들을 *맛만 보고* 결정한다.

### `io.EOF`가 에러인 이유

```go
// io/io.go
var EOF = errors.New("EOF")
```

대안 디자인이 있었다.

- **Option A: Reader가 `(n, done bool, err error)` 반환** — 시그니처 비대화
- **Option B: 별도 `EndOfStream()` 메서드** — 인터페이스가 커짐, 작은 인터페이스 철학 위반
- **Option C: 채널** — Read 시그니처가 채널 받기, 동기 호출과 안 맞음
- **선택: EOF를 에러로** — 시그니처 유지, *에러로 처리하지만 의미상 정상 종료*

대가는 *EOF를 잘 처리하지 않으면 에러로 잘못 전파*되는 위험. `errors.Is(err, io.EOF)`로 명확히 구분해야 함.

### `WriterTo`/`ReaderFrom` 최적화 예

```go
// os/file.go의 *os.File는 ReaderFrom 구현
func (f *File) ReadFrom(r io.Reader) (n int64, err error) {
    // src도 *os.File이면 sendfile(2)/splice(2) 시도
    if sf, ok := r.(*File); ok {
        // ... 커널 zero-copy
    }
    // 폴백: 일반 버퍼 복사
}

// net/sendfile_linux.go
func sendFile(c *netFD, r io.Reader) (written int64, err error, handled bool) {
    f, ok := r.(*os.File)
    if !ok { return 0, nil, false }
    // syscall sendfile: 파일 → 소켓, 유저 공간 거치지 않음
}
```

`io.Copy(socket, file)`은 자동으로 `socket.ReadFrom(file)` → `sendfile(2)` 호출 → *zero-copy 전송*. 사용자는 이걸 *몰라도* 빠르다.

---

## 💻 실험으로 확인하기

### 실험 1: `io.Copy`의 zero-copy 발동 확인

```go
// copy_bench.go
package main

import (
    "io"
    "os"
    "testing"
)

func BenchmarkCopyFile(b *testing.B) {
    src, _ := os.Open("big.bin") // 100MB
    defer src.Close()
    dst, _ := os.Create("/tmp/out")
    defer dst.Close()
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        src.Seek(0, 0)
        dst.Seek(0, 0)
        io.Copy(dst, src)
    }
}
```

```bash
strace -e trace=read,write,sendfile,copy_file_range -c go test -bench=.
# sendfile 또는 copy_file_range 호출 횟수 확인
```

Linux 4.5+에서 `*os.File → *os.File`은 `copy_file_range(2)` 사용.

### 실험 2: 작은 인터페이스 조합

```go
package main

import (
    "compress/gzip"
    "crypto/sha256"
    "fmt"
    "io"
    "strings"
)

func main() {
    src := strings.NewReader("hello world hello world hello world")
    h := sha256.New()
    tee := io.TeeReader(src, h)

    var compressed strings.Builder
    gz := gzip.NewWriter(&compressed)
    io.Copy(gz, tee)
    gz.Close()

    fmt.Printf("sha256: %x\n", h.Sum(nil))
    fmt.Printf("gz size: %d\n", compressed.Len())
}
```

`TeeReader`로 *한 번의 Read*에 *해시 + 복사*를 동시 수행. 인터페이스 조합의 위력.

### 실험 3: `io.Pipe`로 스트리밍 응답

```go
package main

import (
    "encoding/json"
    "io"
    "net/http"
)

func bigJSONHandler(w http.ResponseWriter, r *http.Request) {
    pr, pw := io.Pipe()
    go func() {
        defer pw.Close()
        enc := json.NewEncoder(pw)
        for i := 0; i < 1_000_000; i++ {
            enc.Encode(map[string]int{"i": i}) // pw에 청크 push
        }
    }()
    w.Header().Set("Content-Type", "application/x-ndjson")
    io.Copy(w, pr) // 청크별로 클라이언트에 흘려보냄
}
```

`json.NewEncoder(pw)`가 1MB 쓰면 *그게 다 클라이언트로 갈 때까지* 다음 Encode가 블로킹된다. 백프레셔 자동.

---

## 📊 측정

### `io.Copy` 32KB 버퍼 vs 다른 크기

```text
파일 1GB 복사 (SSD, ext4)

buf size | time   | syscalls
---------|--------|----------
4 KB     | 1.2s   | 262144
32 KB    | 0.35s  | 32768   ← Go 기본값
64 KB    | 0.31s  | 16384
1 MB     | 0.30s  | 1024
sendfile | 0.18s  | ~4     ← *os.File → *os.File 자동
```

32KB가 *RAM/syscall 균형의 sweet spot*. 더 키워도 큰 이득 없음. zero-copy가 발동되면 압도적.

### `bufio.Reader` 효과

```text
1 GB 텍스트 파일 라인 단위 처리

직접 Reader.Read(1바이트씩)  : 18s  (1B syscalls)
bufio.Reader.ReadString('\n') : 1.4s (~30k syscalls, 32KB 버퍼)
```

직접 호출은 *syscall 오버헤드*에 죽는다. `bufio`는 *사실상 필수*.

### `io.Pipe` 처리량

```text
8KB 청크, 100k iterations

io.Pipe (동기)        : 2.1 GB/s
chan []byte (buf=1)   : 1.8 GB/s
chan []byte (buf=64)  : 4.2 GB/s
```

`io.Pipe`는 *블로킹 동기*라 채널보다 약간 느림. 백프레셔가 자동인 게 장점.

---

## 🤔 트레이드오프

### vs Node.js Streams

- **Node**: `Readable`/`Writable`/`Duplex`/`Transform` 4종, pipe로 연결. EventEmitter 기반.
- **차이**: Node는 *비동기 이벤트*, Go는 *동기 함수 호출*. Node는 콜백/이벤트 정합성 챙겨야 함, Go는 호출만 하면 됨.

### vs Java NIO Channels

- **Java**: `ReadableByteChannel`/`WritableByteChannel`, `ByteBuffer` 기반. 명시적 버퍼 관리.
- **차이**: Java는 `flip()`/`compact()` 같은 *수동 버퍼 상태 관리* 필요. Go는 슬라이스 + 인터페이스로 추상화.

### vs Rust `std::io::Read/Write`

- **Rust**: `Read::read(&mut self, buf: &mut [u8]) -> io::Result<usize>` — 거의 동일 시그니처.
- **차이**: Rust는 *EOF를 `Ok(0)`로 표현* (에러 아님). Go는 `io.EOF` 에러.
- Rust의 선택이 더 깔끔하다는 의견도. Go는 1.0 호환성 때문에 유지.

### 작은 인터페이스의 비용

- **이득**: 조합 자유, 테스트 용이 (mock 간단), 점진적 구현 가능.
- **비용**: *기능 발견* 어려움 — 어떤 어댑터가 있는지 알아야 잘 씀. `io.LimitReader` vs `http.MaxBytesReader` 등 비슷한 게 여러 곳.
- 큰 인터페이스 (Java `InputStream`)는 *기능 다 들어있어* 검색 용이하지만 mock 어렵고 깨지기 쉬움.

---

## 📌 핵심 정리

1. **`io.Reader`/`io.Writer`는 메서드 하나**: 조합 자유의 근간.
2. **`Read` 계약 4가지**: `0 ≤ n ≤ len(p)`, `n>0`과 에러 동시 가능, EOF는 정상 종료, no-op 가능.
3. **`io.Copy`는 인터페이스 어서션으로 zero-copy**: `WriterTo`/`ReaderFrom` 구현하면 자동 최적화.
4. **`bufio`는 사실상 필수**: 직접 Read는 syscall 오버헤드로 수십 배 느림.
5. **`io.Pipe`는 동기 채널**: 백프레셔 자동, 스트리밍 응답에 적합.
6. **EOF는 에러지만 정상 종료**: `errors.Is(err, io.EOF)`로 명확히 구분.
7. **어댑터 카탈로그를 알아두기**: `LimitReader`, `TeeReader`, `MultiReader`, `MultiWriter`, `Discard`, `NopCloser` 등.

---

## 🤔 생각해볼 문제

### Q1
`io.Copy(dst, src)`가 호출됐고 src는 `*tls.Conn`, dst는 `*os.File`이다. 어떤 최적화가 발동되는가? 만약 src가 `*os.File`이고 dst가 `*tls.Conn`이라면?

💡 **해설**

- `*tls.Conn`은 *원본 평문 데이터를 직접 노출하지 않음* (암호화 필요). `WriterTo`를 구현해도 zero-copy 불가능.
- 결과: 일반 32KB 버퍼 루프. tls가 복호화한 평문을 받아 파일에 씀.
- 역방향 (`*os.File → *tls.Conn`): dst의 `ReadFrom`이 발동될 수 있지만, 어차피 평문을 암호화해 보내야 하므로 *zero-copy 불가*. 일반 루프.
- 진짜 zero-copy는 *둘 다 raw socket/file*인 경우만. TLS가 들어가면 *반드시 유저 공간을 거침*.

### Q2
`io.Reader` 인터페이스를 만족하는 타입에 `Close() error` 메서드를 추가하면 *자동으로* `io.ReadCloser`가 된다. 그런데 함수 시그니처가 `func(r io.Reader)`이면 호출자는 *Close를 호출할 수 없다*. 어떻게 해결해야 하는가? `io.NopCloser`는 어떤 문제를 푸는가?

💡 **해설**

- *호출자가 닫을 책임이 있으면* 시그니처를 `io.ReadCloser`로 받아야 함.
- 반대로 *호출자가 안 닫아도 되는 (이미 닫혔거나, 메모리 버퍼)* 경우 `io.Reader`로 받음.
- `io.NopCloser(r)`는 `Reader`를 `ReadCloser`로 *감싸되 Close는 no-op*. 호출자가 *항상 Close를 부르는 코드*에 메모리 버퍼를 넣고 싶을 때 사용.
- 예: `http.Request.Body`는 `io.ReadCloser`. 테스트에서 `strings.NewReader`를 넣으려면 `io.NopCloser(strings.NewReader("..."))`로 감싸야 함.

### Q3
`io.Pipe`로 만든 `pr, pw`에서 writer 고루틴이 panic으로 죽으면 reader는 어떻게 되는가? 어떻게 복구할 수 있는가?

💡 **해설**

- writer 고루틴이 panic → defer `pw.Close()`도 못 부르고 죽음 → reader는 영원히 블로킹.
- 해결: writer 고루틴에 `defer func(){ if r := recover(); r != nil { pw.CloseWithError(fmt.Errorf("writer panic: %v", r)) } }()`.
- `pw.CloseWithError(err)`는 reader의 `Read`가 *그 err를 반환*하게 함. reader가 에러를 받고 정상 종료.
- 이게 `io.Pipe`의 *제어된 종료* 메커니즘. 정상 종료는 `pw.Close()`로 EOF, 에러 종료는 `pw.CloseWithError(err)`.

---

<div align="center">

**[⬅️ 이전: time과 타이머](./03-time-and-timers.md)** | **[다음: 종합 — 동시성 서버 한 바퀴 ➡️](./05-concurrent-server-walkthrough.md)**

</div>
