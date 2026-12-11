# Bevezetés

## Hálózati I/O

A Tcl `socket` parancsával TCP kliens- és kiszolgálócsatornákat hozhatsz létre, amelyek a `gets`, `puts`, `chan configure` és `chan event` parancsokkal ugyanúgy működnek, mint a fájlcsatornák.

### TCP-kiszolgáló létrehozása a `socket -server` használatával

A bejövő TCP-kapcsolatok figyeléséhez add át a `socket` parancsnak a `-server callback` kapcsolót.
Ha a `0` portot adod meg, az operációs rendszer választ egy szabad, ideiglenes portot, a `-myaddr 127.0.0.1` pedig a helyi loopback interfészre korlátozza a kapcsolatokat:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

A `chan configure $srv -sockname` egy háromelemű listát ad vissza, `{address hostname port}`, így a `2` index adja az operációs rendszer által kiosztott tényleges portszámot.

### Csatlakozás TCP kliensként

A `socket ?-async? host port` használatával klienskapcsolatot nyithatsz egy kiszolgálóhoz.
Egy egyszálú, eseményvezérelt programban (például amikor a kliens és a kiszolgáló ugyanabban a `tclsh` folyamatban fut) add át az `-async` és a `-blocking 0` kapcsolót, hogy egyik fél se akassza meg az eseményciklust:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Pufferelés és eseményvezérelt kérés-válasz

A socketek alapértelmezés szerint `full` pufferelést használnak, ami azt jelenti, hogy a `puts $sock "PING"` akár a memóriában is maradhat, amíg a puffer meg nem telik, vagy a socket be nem zárul.
A kérés-válasz socketeken állítsd be a `-buffering line` beállítást (vagy hívd meg kifejezetten a `flush $sock` parancsot), hogy minden újsorral lezárt üzenet azonnal elmenjen:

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

A `vwait` használatával lépj be az eseményciklusba, hogy a kiszolgáló accept-visszahívója és a kliens `readable` kezelői lefuthassanak, majd a végén zárd be a kliens és a kiszolgáló socketjét is.
