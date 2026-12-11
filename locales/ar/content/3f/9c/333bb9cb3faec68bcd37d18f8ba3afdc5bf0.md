# مقدمة

## الإدخال والإخراج عبر الشبكة

يُنشئ الأمر `socket` في Tcl قنوات خادم وعميل TCP تعمل مع `gets` و`puts` و`chan configure` و`chan event` تمامًا كما تعمل قنوات الملفات.

### إنشاء خادم TCP باستخدام `socket -server`

مرّر `-server callback` إلى `socket` للاستماع إلى اتصالات TCP الواردة على منفذ ما.
وتمرير المنفذ `0` يطلب من نظام التشغيل اختيار منفذ مؤقت متاح، بينما يقيّد `-myaddr 127.0.0.1` الاتصالات بواجهة الاسترجاع المحلية:

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

تُرجع `chan configure $srv -sockname` قائمة من ثلاثة عناصر `{address hostname port}`، لذا يعطي الفهرس `2` رقم المنفذ الفعلي الذي خصّصه نظام التشغيل.

### الاتصال كعميل TCP

استخدم `socket ?-async? host port` لفتح اتصال عميل بخادم.
في برنامج أحادي الخيط قائم على الأحداث (كما عندما يعمل العميل والخادم في العملية `tclsh` نفسها)، مرّر `-async` و`-blocking 0` حتى لا يعطّل أي من الجانبين حلقة الأحداث:

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### التخزين المؤقت والطلب والاستجابة القائم على الأحداث

افتراضيًا، تستخدم المقابس التخزين المؤقت `full`، أي أن `puts $sock "PING"` قد يبقى في الذاكرة حتى يمتلئ المخزن المؤقت أو يُغلق المقبس.
اضبط `-buffering line` على مقابس الطلب والاستجابة (أو استدعِ `flush $sock` صراحةً) حتى تُرسل كل رسالة تنتهي بسطر جديد فورًا:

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

ادخل حلقة الأحداث باستخدام `vwait` حتى يتمكن رد النداء الخاص بالاستقبال في الخادم ومعالجات `readable` في العميل من العمل، ثم أغلق مقبسي العميل والخادم عند الانتهاء.
