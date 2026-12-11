# مقدمه

## فضاهای نام

به‌طور پیش‌فرض، رویه‌ها و متغیرهای سطح بالا در Tcl در «فضای نام» سراسری (`::`) قرار می‌گیرند. با بزرگ‌تر شدن برنامه‌ها، قرار دادن همه‌چیز در `::` خطر تداخل اسم‌ها را به همراه دارد. فضاهای نام، دستورها و متغیرهای مرتبط را در محدوده‌های جداگانه گروه‌بندی می‌کنند، تقریباً شبیه ماژول‌ها یا بسته‌ها در زبان‌های دیگر.

### ساختن یک فضای نام (`namespace eval`)

از `namespace eval name script` استفاده کنید تا یک فضای نام بسازید (اگر از قبل وجود نداشته باشد) و `script` را درون آن ارزیابی کنید:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

داخل `namespace eval`، دستور `proc` دستورها را در همان فضای نام تعریف می‌کند، نه در `::`. بیرون از فضای نام، دستور را با مشخص کردن اسمش به‌همراه `::` فراخوانی می‌کنید، مثلاً `math::double` یا `::math::double`. اگر دوباره `namespace eval` را با همان اسم صدا بزنید، Tcl همان فضای نام موجود را باز می‌کند و اسکریپت جدید را در آن ارزیابی می‌کند.

### متغیرهای فضای نام (`variable`)

از `variable` درون `namespace eval` استفاده کنید تا متغیری با محدوده‌ی فضای نام اعلام کنید و از `variable` درون یک `proc` استفاده کنید تا به آن متغیر فضای نام پیوند بزنید:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

داخل یک `proc`، دستور `variable value` اسم محلی `value` را به `counter::value` پیوند می‌دهد؛ یعنی به متغیری در فضای نامی که رویه در آن تعریف شده است، نه فضای نام فراخوان.

### صادر کردن دستورها و آنسمبل‌ها

به جای اینکه فراخوان‌ها را مجبور کنید `math::double` یا `counter::next` را تایپ کنند، می‌توانید یک فضای نام را با `namespace export` و `namespace ensemble create` به شکل یک دستور واحد با زیردستورها در معرض دید بگذارید (درست مثل `string` یا `dict`):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

تنها دستورهای صادرشده زیردستورهای آنسمبل `math` می‌شوند؛ `helper` خصوصی و درون فضای نام باقی می‌ماند (`math::helper`). می‌توانید چندین دستور را در `namespace export` فهرست کنید یا `*` را بدهید تا همه‌ی دستورهای فضای نام صادر شوند.

### وارد کردن و فضای نام جاری

همچنین می‌توانید دستورهای صادرشده‌ی فضای نامی دیگر را مستقیماً با `namespace import` به محدوده‌ی جاری بیاورید:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

داخل یک فضای نام یا رویه، `namespace current` نام کاملاً مشخص‌شده‌ی فضای نام جاری را برمی‌گرداند (مثلاً `::math` یا `::`).
