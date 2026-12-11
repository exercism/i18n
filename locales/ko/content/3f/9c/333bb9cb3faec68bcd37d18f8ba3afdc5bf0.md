# 소개

## 네트워크 입출력

Tcl의 `socket` 명령은 TCP 클라이언트와 서버 채널을 만들어요. 이 채널들은 파일 채널과 똑같이 `gets`, `puts`, `chan configure`, `chan event`와 함께 동작해요.

### `socket -server`로 TCP 서버 만들기

`socket`에 `-server callback`을 넘기면 해당 포트로 들어오는 TCP 연결을 기다려요.
포트로 `0`을 넘기면 운영체제가 사용 가능한 임시 포트를 골라 주고, `-myaddr 127.0.0.1`은 연결을 로컬 루프백 인터페이스로 제한해요:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname`은 세 개의 원소로 이루어진 리스트 `{address hostname port}`를 반환해요. 그래서 인덱스 `2`에 운영체제가 할당한 실제 포트 번호가 들어 있어요.

### TCP 클라이언트로 접속하기

`socket ?-async? host port`를 사용하면 서버에 클라이언트 연결을 열 수 있어요.
스레드가 하나인 이벤트 기반 프로그램에서(예를 들어 클라이언트와 서버가 같은 `tclsh` 프로세스에서 실행되는 경우)는 `-async`와 `-blocking 0`을 넘겨서 어느 쪽도 이벤트 루프를 막지 않게 해요:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### 버퍼링과 이벤트 기반 요청/응답

기본적으로 소켓은 `full` 버퍼링을 사용해요. 그래서 `puts $sock "PING"`으로 보낸 데이터가 버퍼가 가득 차거나 소켓이 닫힐 때까지 메모리에 남아 있을 수 있어요.
요청/응답용 소켓에는 `-buffering line`을 설정하거나 `flush $sock`을 직접 호출해서, 줄바꿈으로 끝나는 메시지가 곧바로 전송되게 해요:

```tcl
proc handleClient {sock} {
    if {[gets $sock line] >= 0} {
        puts $sock "ECHO: $line"
    } elseif {[eof $sock]} {
        chan event $sock readable {}
        close $sock
    }
}
```

`vwait`로 이벤트 루프에 들어가면 서버의 accept 콜백과 클라이언트의 `readable` 핸들러가 실행될 수 있어요. 작업이 끝나면 클라이언트와 서버 소켓을 모두 닫아요.
