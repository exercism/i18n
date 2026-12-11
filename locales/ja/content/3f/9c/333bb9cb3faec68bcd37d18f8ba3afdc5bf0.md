# はじめに

## ネットワークI/O

Tclの`socket`コマンドは、TCPのクライアントとサーバーのチャネルを作ります。これらのチャネルは、ファイルのチャネルと同じように`gets`、`puts`、`chan configure`、`chan event`で扱えます。

### `socket -server`でTCPサーバーを作る

`socket`に`-server callback`を渡すと、ポートへのTCP接続を待ち受けます。ポートに`0`を渡すと、使用可能な一時ポートを選ぶようオペレーティングシステムに依頼できます。また、`-myaddr 127.0.0.1`を付けると、接続をローカルのループバックインターフェースに限定できます。

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname`は3つの要素からなるリスト`{address hostname port}`を返すので、インデックス`2`を指定すれば、OSが割り当てた実際のポート番号が得られます。

### TCPクライアントとして接続する

サーバーへのクライアント接続を開くには、`socket ?-async? host port`を使います。シングルスレッドのイベント駆動型プログラム（クライアントとサーバーが同じ`tclsh`プロセスで動いている場合など）では、`-async`と`-blocking 0`を渡して、どちらの側もイベントループを止めないようにします。

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### バッファリングとイベント駆動のリクエスト/レスポンス

デフォルトでは、ソケットは`full`バッファリングを使います。つまり、`puts $sock "PING"`はバッファがいっぱいになるかソケットが閉じるまで、メモリ上にとどまることがあります。リクエストとレスポンスをやり取りするソケットでは`-buffering line`を設定する（または明示的に`flush $sock`を呼ぶ）と、改行で区切られた各メッセージがすぐに送信されます。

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

サーバーのacceptコールバックとクライアントの`readable`ハンドラーを動かすために、`vwait`でイベントループに入ります。終わったら、クライアントとサーバーの両方のソケットを閉じましょう。
