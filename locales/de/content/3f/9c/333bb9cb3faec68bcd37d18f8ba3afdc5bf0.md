# Einführung

## Netzwerk-I/O

Der Befehl `socket` in Tcl erzeugt TCP-Client- und Server-Channels, die mit `gets`, `puts`, `chan configure` und `chan event` genauso funktionieren wie Datei-Channels.

### Einen TCP-Server mit `socket -server` erzeugen

Übergib `-server callback` an `socket`, um auf eingehende TCP-Verbindungen an einem Port zu lauschen.
Mit Port `0` bittest du das Betriebssystem, einen freien kurzlebigen Port auszuwählen, und `-myaddr 127.0.0.1` beschränkt Verbindungen auf die lokale Loopback-Schnittstelle:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` gibt eine Liste mit drei Elementen `{address hostname port}` zurück, Index `2` liefert also die tatsächliche Portnummer, die das Betriebssystem vergeben hat.

### Als TCP-Client verbinden

Mit `socket ?-async? host port` öffnest du eine Client-Verbindung zu einem Server.
In einem einthreadigen, ereignisgesteuerten Programm (etwa wenn Client und Server im selben `tclsh`-Prozess laufen) übergibst du `-async` und `-blocking 0`, damit keine der beiden Seiten die Ereignisschleife blockiert:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Puffern und ereignisgesteuerte Anfrage/Antwort

Standardmäßig verwenden Sockets `full`-Pufferung. Das heißt, `puts $sock "PING"` kann im Speicher liegen bleiben, bis der Puffer voll ist oder der Socket geschlossen wird.
Setze bei Anfrage/Antwort-Sockets `-buffering line` (oder rufe ausdrücklich `flush $sock` auf), damit jede mit einem Zeilenumbruch abgeschlossene Nachricht sofort gesendet wird:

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

Betritt die Ereignisschleife mit `vwait`, damit der Accept-Callback des Servers und die `readable`-Handler der Clients laufen können, und schließe am Ende sowohl Client- als auch Server-Sockets.
