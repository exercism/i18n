# مقدمه

## ورودی/خروجی شبکه

دستور `socket` در Tcl کانال‌های کلاینت و سرور TCP می‌سازد که درست مثل کانال‌های فایل با `gets`، `puts`، `chan configure` و `chan event` کار می‌کنند.

### ساختن سرور TCP با `socket -server`

برای گوش دادن به اتصال‌های TCP ورودی روی یک پورت، `-server callback` را به `socket` بدهید.
اگر پورت `0` را بدهید، از سیستم‌عامل می‌خواهید یک پورت موقت آزاد انتخاب کند، و `-myaddr 127.0.0.1` اتصال‌ها را به رابط loopback محلی محدود می‌کند:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` یک فهرست سه‌عضوی `{address hostname port}` برمی‌گرداند، پس اندیس `2` شماره‌ی پورت واقعی‌ای را می‌دهد که سیستم‌عامل تعیین کرده است.

### اتصال به عنوان کلاینت TCP

برای باز کردن یک اتصال کلاینت به سرور از `socket ?-async? host port` استفاده کنید.
در برنامه‌ای تک‌رشته‌ای و رویدادمحور (مثلاً وقتی کلاینت و سرور در همان فرایند `tclsh` اجرا می‌شوند)، `-async` و `-blocking 0` را بدهید تا هیچ‌کدام از دو طرف حلقه‌ی رویداد را متوقف نکند:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### بافر کردن و درخواست/پاسخ رویدادمحور

به‌طور پیش‌فرض سوکت‌ها از بافر `full` استفاده می‌کنند، یعنی ممکن است `puts $sock "PING"` در حافظه بماند تا بافر پر شود یا سوکت بسته شود.
روی سوکت‌های درخواست/پاسخ `-buffering line` را تنظیم کنید (یا صریحاً `flush $sock` را فراخوانی کنید) تا هر پیامی که با خط جدید پایان می‌یابد بلافاصله فرستاده شود:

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

با `vwait` وارد حلقه‌ی رویداد شوید تا callback پذیرش سرور و گرداننده‌های `readable` کلاینت بتوانند اجرا شوند، و وقتی کار تمام شد هم سوکت کلاینت و هم سوکت سرور را ببندید.
