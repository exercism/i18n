# مقدمه

## مدیریت خطا

در Tcl، خطاها شیءهای استثنای خاصی نیستند؛ بلکه **کدهای بازگشتی** هستند که یک پیام خطا و متادیتا همراهشان است.
هر دستور در کنار نتیجه‌ی عادی خود (مقداری که `return` یا آخرین دستور تولید می‌کند) یک کد وضعیت عددی داخلی هم تولید می‌کند: `0` (`ok`) برای پایان عادی و `1` (`error`) وقتی خطایی رخ می‌دهد.
معمولاً فقط مقدار نتیجه را می‌بینید، چون Tcl کد `0` (`ok`) را بی‌صدا مدیریت می‌کند.
اما وقتی دستوری کد خطا (`1`) تولید می‌کند، Tcl اجرای عادی را متوقف می‌کند و پشته‌ی فراخوانی را باز می‌کند تا وقتی که یک هندلر `try` یا `catch` آن را بگیرد یا اسکریپت پایان یابد.

### ایجاد خطا (`error`، `throw` و `return -code error`)

Tcl سه روش اصلی برای اعلام خطا در اختیارتان می‌گذارد:

- `error message` یک خطای عمومی با پیام داده‌شده ایجاد می‌کند.
- `throw typeWords message` خطایی با یک کد خطای ساخت‌یافته (واژه‌های جدا‌شده با فاصله داخل آکولاد، مانند `{INPUT INVALID_PORT}`) و یک `message` قابل‌خواندن برای انسان ایجاد می‌کند.
- `return -code error -errorcode typeWords message` خطایی را مستقیم از یک رویه و همراه با متادیتای اختیاری برمی‌گرداند.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

هرگاه فراخوان‌ها لازم دارند دسته‌های مشخص خطا را به‌صورت برنامه‌ای از هم تشخیص دهند، از `throw` (یا `return -code error -errorcode ...`) استفاده کنید.

### مدیریت ساخت‌یافته با `try`

دستور `try` یک بدنه را ارزیابی می‌کند و اجرا را به بندهای `trap`، `on` و `finally` می‌سپارد:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` خطاهایی را تطبیق می‌دهد که `-errorcode` آن‌ها با `pattern` شروع می‌شود (برای نمونه، `trap {INPUT}` با `{INPUT INVALID_PORT}` تطبیق می‌یابد).
  بندها به ترتیب بررسی می‌شوند، پس الگوهای خاص‌تر را پیش از الگوهای عمومی‌تر قرار دهید.
- `on code {msgVar}` بر اساس کد بازگشتی تطبیق می‌دهد (`ok`، `error`، `return`، `break`، `continue` یا یک عدد صحیح).
  `on error` هر خطایی را بدون توجه به `-errorcode` آن می‌گیرد.
- `finally body` همیشه بعد از پایان `try` (و هر هندلر منطبق) اجرا می‌شود، چه موفق شده باشد چه خطا داده باشد.

فهرست متغیرها `{msgVar}` می‌تواند `{}` هم باشد اگر به پیام نیازی ندارید، یا `{msgVar optsVar}` تا یک دیکشنری گزینه‌ها را هم بگیرد (دیکشنری‌ها جای دیگری در مسیر یادگیری بحث می‌شوند).

### سرکوب سریع با `catch`

برای بررسی‌های ساده، `catch` یک اسکریپت را ارزیابی می‌کند و کد بازگشتی عددی آن را برمی‌گرداند (`0` برای `ok`، `1` برای `error`).
همچنین نتیجه‌ی اسکریپت (یا پیام خطا) را در یک متغیر اختیاری ذخیره می‌کند:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

برای مدیریت خطای چندشاخه‌ای یا تضمین پاک‌سازی، `try` را به `catch` ترجیح دهید.
