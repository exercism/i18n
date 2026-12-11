# Вступ

## Мережевий ввід і вивід

Команда `socket` у Tcl створює клієнтські та серверні канали TCP, які працюють із `gets`, `puts`, `chan configure` і `chan event` так само, як і з файловими каналами.

### Створення TCP-сервера за допомогою `socket -server`

Передаємо `-server callback` у `socket`, щоб слухати вхідні TCP-зʼєднання на порту.
Якщо передати порт `0`, ми просимо операційну систему вибрати доступний ефемерний порт, а `-myaddr 127.0.0.1` обмежує зʼєднання локальним інтерфейсом зворотного звʼязку:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

Команда `chan configure $srv -sockname` повертає список із трьох елементів `{address hostname port}`, тому за індексом `2` ми отримуємо фактичний номер порту, призначений операційною системою.

### Підключення як TCP-клієнт

Щоб відкрити клієнтське зʼєднання із сервером, використовуємо `socket ?-async? host port`.
В однопотоковій програмі, керованій подіями (наприклад, коли клієнт і сервер працюють в одному процесі `tclsh`), передаємо `-async` і `-blocking 0`, щоб жодна зі сторін не блокувала цикл подій:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Буферизація та керований подіями обмін «запит-відповідь»

За типовим налаштуванням сокети використовують `full` буферизацію, тобто `puts $sock "PING"` може залишатися в памʼяті, доки буфер не заповниться або сокет не закриється.
Встановлюємо `-buffering line` для сокетів обміну «запит-відповідь» (або явно викликаємо `flush $sock`), щоб кожне повідомлення, завершене переведенням рядка, надсилалося негайно:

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

Заходимо в цикл подій через `vwait`, щоб могли працювати серверна функція зворотного виклику, яка приймає зʼєднання, та клієнтські обробники `readable`, а після завершення закриваємо і клієнтський, і серверний сокети.
