# 簡介

## 網路 I/O

Tcl 的`socket`指令會建立 TCP 用戶端與伺服器通道，這些通道可以像檔案通道一樣搭配`gets`、`puts`、`chan configure`和`chan event`使用。

### 用 `socket -server` 建立 TCP 伺服器

把`-server callback`傳給`socket`，就能在某個連接埠上監聽進來的 TCP 連線。
連接埠傳`0`會請作業系統挑一個可用的臨時連接埠，而`-myaddr 127.0.0.1`則會把連線限制在本機回送介面上：

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname`會回傳一個三元素的陣列`{address hostname port}`，所以索引`2`就是作業系統實際指派的連接埠號。

### 以 TCP 用戶端身分連線

使用`socket ?-async? host port`開啟通往伺服器的用戶端連線。
在單執行緒的事件驅動程式裡（例如用戶端和伺服器跑在同一個`tclsh`行程中），請傳入`-async`和`-blocking 0`，這樣雙方都不會卡住事件迴圈：

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### 緩衝與事件驅動的請求／回應

預設情況下，socket 使用`full`緩衝，也就是說`puts $sock "PING"`可能會一直留在記憶體裡，直到緩衝區滿了或 socket 關閉為止。
在請求／回應類型的 socket 上設定`-buffering line`（或明確呼叫`flush $sock`），讓每一則以換行結尾的訊息立刻送出：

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

用`vwait`進入事件迴圈，讓伺服器的接受回呼與用戶端的`readable`處理函式能夠執行，並在結束時關閉用戶端與伺服器的 socket。
