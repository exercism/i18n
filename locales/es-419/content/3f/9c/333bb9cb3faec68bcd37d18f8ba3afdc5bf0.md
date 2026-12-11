# Introducción

## Entrada/salida de red

El comando `socket` de Tcl crea canales TCP de cliente y de servidor que funcionan con `gets`, `puts`, `chan configure` y `chan event` igual que los canales de archivo.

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

`chan configure $srv -sockname` devuelve una lista de tres elementos, `{address hostname port}`, así que el índice `2` da el número de puerto real que asignó el sistema operativo.

### Conectarse como cliente TCP

Usa `socket ?-async? host port` para abrir una conexión de cliente hacia un servidor.
En un programa de un solo hilo basado en eventos (por ejemplo, cuando un cliente y un servidor se ejecutan en el mismo proceso `tclsh`), pasa `-async` y `-blocking 0` para que ninguno de los dos lados bloquee el bucle de eventos:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### El buffer y la solicitud/respuesta basadas en eventos

De forma predeterminada, los sockets usan el buffer `full`, lo que significa que `puts $sock "PING"` puede quedarse en memoria hasta que el buffer se llene o el socket se cierre.
Configura `-buffering line` en los sockets de solicitud/respuesta (o llama explícitamente a `flush $sock`) para que cada mensaje terminado en salto de línea se envíe de inmediato:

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

Entra al bucle de eventos con `vwait` para que puedan ejecutarse el callback de aceptación del servidor y los manejadores `readable` del cliente, y cierra tanto el socket del cliente como el del servidor cuando termines.
