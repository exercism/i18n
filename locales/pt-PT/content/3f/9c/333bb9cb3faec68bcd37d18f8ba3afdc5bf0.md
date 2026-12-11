# Introdução

## Entrada/saída de rede

O comando `socket` do Tcl cria canais TCP de cliente e de servidor que funcionam com `gets`, `puts`, `chan configure` e `chan event`, tal como os canais de ficheiro.

### Criar um servidor TCP com `socket -server`

Passa `-server callback` ao `socket` para ficar à escuta de ligações TCP recebidas numa porta.
Passar a porta `0` pede ao sistema operativo que escolha uma porta efémera disponível, e `-myaddr 127.0.0.1` restringe as ligações à interface de loopback local:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` devolve uma lista de três elementos `{address hostname port}`, por isso o índice `2` dá o número da porta que o sistema operativo atribuiu de facto.

### Ligar como cliente TCP

Usa `socket ?-async? host port` para abrir uma ligação de cliente a um servidor.
Num programa orientado a eventos com um só thread (como quando um cliente e um servidor correm no mesmo processo `tclsh`), passa `-async` e `-blocking 0` para que nenhum dos lados bloqueie o ciclo de eventos:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Buffering e pedido/resposta orientados a eventos

Por omissão, os sockets usam buffering `full`, o que significa que `puts $sock "PING"` pode ficar em memória até o buffer encher ou o socket fechar.
Define `-buffering line` nos sockets de pedido/resposta (ou chama `flush $sock` explicitamente) para que cada mensagem terminada por uma nova linha seja enviada de imediato:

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

Entra no ciclo de eventos com `vwait` para que o callback de aceitação do servidor e os handlers `readable` do cliente possam correr, e fecha os sockets do cliente e do servidor quando terminares.
