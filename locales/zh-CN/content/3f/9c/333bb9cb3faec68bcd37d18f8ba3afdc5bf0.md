# 简介

## 网络 I/O

Tcl 的`socket`命令可以创建 TCP 客户端通道和服务器通道，它们能像文件通道一样配合`gets`、`puts`、`chan configure`和`chan event`使用。

### 用`socket -server`创建 TCP 服务器

给`socket`传入`-server callback`，就能在某个端口上监听进来的 TCP 连接。
传入端口`0`会让操作系统挑一个可用的临时端口，而`-myaddr 127.0.0.1`会把连接限制在本机回环接口上：

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname`返回一个三元素列表`{address hostname port}`，所以下标`2`给出的就是操作系统实际分配的端口号。

### 作为 TCP 客户端连接

用`socket ?-async? host port`可以打开一条到服务器的客户端连接。
在单线程的事件驱动程序里（比如客户端和服务器跑在同一个`tclsh`进程中），要传入`-async`和`-blocking 0`，这样两边都不会把事件循环卡住：

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### 缓冲与事件驱动的请求/响应

默认情况下，套接字使用`full`缓冲，也就是说`puts $sock "PING"`可能会一直留在内存里，直到缓冲区写满或套接字关闭。
在请求/响应式的套接字上设置`-buffering line`（或者显式调用`flush $sock`），这样每条以换行结尾的消息都会立刻发出去：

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

用`vwait`进入事件循环，服务器的 accept 回调和客户端的`readable`处理器才能运行；结束后记得把客户端和服务器套接字都关闭。
