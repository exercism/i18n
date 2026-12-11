# Introduzione

## I/O di rete

Il comando `socket` di Tcl crea canali client e server TCP che funzionano con `gets`, `puts`, `chan configure` e `chan event` proprio come i canali dei file.

### Creare un server TCP con `socket -server`

Passa `-server callback` a `socket` per ascoltare le connessioni TCP in arrivo su una porta.
Passando la porta `0` chiedi al sistema operativo di scegliere una porta effimera disponibile, e `-myaddr 127.0.0.1` limita le connessioni all'interfaccia di loopback locale:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` restituisce un array di tre elementi `{address hostname port}`, quindi l'indice `2` dà il numero di porta effettivo assegnato dal sistema operativo.

### Connettersi come client TCP

Usa `socket ?-async? host port` per aprire una connessione client verso un server.
In un programma a singolo thread guidato dagli eventi (per esempio quando client e server girano nello stesso processo `tclsh`), passa `-async` e `-blocking 0` in modo che nessuna delle due parti blocchi il ciclo degli eventi:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Buffering e richiesta/risposta guidate dagli eventi

Per impostazione predefinita, i socket usano il buffering `full`, il che significa che `puts $sock "PING"` può restare in memoria finché il buffer non si riempie o il socket non viene chiuso.
Imposta `-buffering line` sui socket di richiesta/risposta (oppure chiama esplicitamente `flush $sock`) in modo che ogni messaggio terminato da newline venga inviato subito:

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

Entra nel ciclo degli eventi con `vwait` in modo che il callback di accettazione del server e gli handler `readable` del client possano essere eseguiti, e chiudi sia il socket del client sia quello del server quando hai finito.
