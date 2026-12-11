# Introducción

## E/S de red

El comando `socket` de Tcl crea canales TCP de cliente y de servidor que funcionan con `gets`, `puts`, `chan configure` y `chan event` igual que los canales de fichero.

### Crear un servidor TCP con `socket -server`

Pasa `-server callback` a `socket` para escuchar conexiones TCP entrantes en un puerto.
Si pasas el puerto `0`, le pides al sistema operativo que elija un puerto efímero disponible, y `-myaddr 127.0.0.1` restringe las conexiones a la interfaz de loopback local:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` devuelve una lista de tres elementos `{address hostname port}`, así que el índice `2` da el número de puerto real que asigna el sistema operativo.

### Conectarse como cliente TCP

Usa `socket ?-async? host port` para abrir una conexión de cliente a un servidor.
En un programa dirigido por eventos y de un solo hilo (como cuando un cliente y un servidor se ejecutan en el mismo proceso `tclsh`), pasa `-async` y `-blocking 0` para que ninguna de las dos partes bloquee el bucle de eventos:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Almacenamiento en búfer y petición/respuesta dirigidas por eventos

De forma predeterminada, los sockets usan almacenamiento en búfer `full`, lo que significa que `puts $sock "PING"` puede quedarse en memoria hasta que el búfer se llene o el socket se cierre.
Configura `-buffering line` en los sockets de petición/respuesta (o llama a `flush $sock` de forma explícita) para que cada mensaje terminado en salto de línea se envíe de inmediato:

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

Entra en el bucle de eventos con `vwait` para que puedan ejecutarse el callback de aceptación del servidor y los manejadores `readable` del cliente, y cierra tanto el socket del cliente como el del servidor cuando termines.
