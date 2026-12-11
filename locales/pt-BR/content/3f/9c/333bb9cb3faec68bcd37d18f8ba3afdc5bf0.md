# Introdução

## Entrada e saída de rede

O comando `socket` do Tcl cria canais de cliente e servidor TCP que funcionam com `gets`, `puts`, `chan configure` e `chan event` exatamente como canais de arquivo.

### Criando um servidor TCP com `socket -server`

Passe `-server callback` para `socket` para escutar conexões TCP de entrada em uma porta.
Passar a porta `0` pede ao sistema operacional que escolha uma porta efêmera disponível, e `-myaddr 127.0.0.1` restringe as conexões à interface de loopback local:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` retorna uma lista de três elementos `{address hostname port}`, então o índice `2` dá o número real da porta atribuída pelo sistema operacional.

### Conectando como cliente TCP

Use `socket ?-async? host port` para abrir uma conexão de cliente com um servidor.
Em um programa orientado a eventos de thread única (como quando um cliente e um servidor rodam no mesmo processo `tclsh`), passe `-async` e `-blocking 0` para que nenhum dos lados trave o laço de eventos:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Buffering e o modelo de requisição/resposta orientado a eventos

Por padrão, os sockets usam buffering `full`, o que significa que `puts $sock "PING"` pode ficar na memória até o buffer encher ou o socket fechar.
Configure `-buffering line` nos sockets de requisição/resposta (ou chame `flush $sock` explicitamente) para que cada mensagem terminada em nova linha seja enviada imediatamente:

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

Entre no laço de eventos com `vwait` para que o callback de accept do servidor e os handlers `readable` do cliente possam rodar, e feche tanto o socket do cliente quanto o do servidor quando terminar.
