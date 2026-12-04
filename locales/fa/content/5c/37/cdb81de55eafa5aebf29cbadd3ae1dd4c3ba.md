# پیمایش لیست

Tcl پیمایش لیست را الگویی کلی و ترکیب‌پذیر می‌داند که میان `foreach`، `lmap` و `lfilter` مشترک است.
این دستورها در کنار `lseq` برای تولید بازه‌های عددی به شما اجازه می‌دهند بدون شمارنده‌ی دستی اندیس یا متغیرهای انباشتگر قابل تغییر، لیست بسازید، تبدیل کنید، فیلتر کنید و پیمایش کنید.

## `foreach` چندمتغیره

`foreach` در شکل کلی‌اش پیش از بدنه‌ی حلقه یک یا چند جفت از لیست متغیرها و لیست مقدارها می‌پذیرد:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

وقتی یک لیست رکوردهای گروه‌بندی‌شده را پشت‌سرهم نگه می‌دارد (مثل جفت‌های کلید-مقدار، مختصات یا جدول‌های تخت)، لیستی از اسم متغیرها را که داخل آکولاد است به‌عنوان `varlist1` بدهید:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

اگر طول لیست مضرب دقیقی از تعداد متغیرها نباشد، متغیرهای باقی‌مانده در آخرین تکرار برابر با `""` قرار می‌گیرند:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` چندلیستی

برای پیمایش هم‌زمان دو لیست یا بیشتر، آرگومان‌های لیست متغیر و لیست مقدار را یکی‌درمیان پیش از بدنه قرار دهید:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

حلقه به تعداد تکرارهایی اجرا می‌شود که بلندترین لیست لازم دارد.
لیست‌های کوتاه‌تر وقتی عناصرشان تمام شود `""` برمی‌گردانند.
همچنین می‌توانید باز کردن چند متغیر از یک لیست و پیمایش چندلیستی را در یک فراخوانی `foreach` با هم ترکیب کنید:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## تبدیل لیست‌ها با `lmap`

`lmap` همان شکل کلی `foreach` را دارد، اما لیست تازه‌ای برمی‌گرداند که نتیجه‌ی بدنه‌ی هر تکرار را در خود دارد:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

استفاده از `continue` در داخل `lmap` باعث می‌شود برای آن تکرار عنصری به نتیجه افزوده نشود و `break` حلقه را زودتر تمام می‌کند و در همان حال عناصر جمع‌آوری‌شده تا آن لحظه را برمی‌گرداند:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

بهتر است به‌جای ساختن یک لیست خالی و فراخوانی `lappend` داخل `foreach`، از `lmap` استفاده کنید.
توجه کنید که `lmap` مقدارمحور است و لیست ورودی را تغییر نمی‌دهد.

## فیلتر کردن لیست‌ها با `lfilter` (Tcl ۹.۱)

`lfilter` (که در Tcl ۹.۱ معرفی شد) همان شکل کلی حلقه را دارد:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

این دستور `body` را برای هر تکرار ارزیابی می‌کند و عناصری را نگه می‌دارد که اسکریپت برایشان مقدار منطقی «درست» برمی‌گرداند:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### نکات ظریف مهم درباره‌ی `lfilter`

- **بدنه یک اسکریپت Tcl است، نه یک عبارت `expr`**: بنویسید `{expr {$n > 3}}`، نه `{$n > 3}`.
  عبارتی خالی مثل `{$n > 3}` می‌کوشد عدد جای‌گذاری‌شده را به‌عنوان اسم یک دستور فراخوانی کند و شکست می‌خورد.
- **جمع‌آوری چندمتغیره و چندلیستی**: وقتی `lfilter` از چند متغیر یا چند لیست استفاده می‌کند، فقط مقدار **اولین متغیر در اولین لیست متغیرها** در نتیجه جمع می‌شود:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` و `break`**: درست مثل `lmap`، دستور `continue` عنصر جاری را رد می‌کند (بدون اینکه نگهش دارد) و `break` تکرار را زودتر متوقف می‌کند و عناصر جمع‌آوری‌شده تا آن لحظه را برمی‌گرداند.

## تولید دنباله‌ها با `lseq` (Tcl ۹.۰)

`lseq` (که در Tcl ۹.۰ معرفی شد) بدون نیاز به حلقه‌ی `for` یک لیست از اعداد (صحیح یا اعشاری) تولید می‌کند:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

همچنین می‌توانید گام را با `by` یا تعداد ثابت عناصر را با `count` مشخص کنید:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### دام‌های رایج `lseq`

- **جهت و علامت گام**: `lseq 5 to 1` به‌طور خودکار با گام `-1` حرکت می‌کند، اما اگر گامی صریح با `by` بدهید که علامتش شما را از مقدار پایان دور کند (مثل `lseq 1 to 5 by -1`)، `lseq` یک لیست خالی `{}` برمی‌گرداند.
- **کلیدواژه‌ی `from` وجود ندارد**: `lseq` مقدار `start` را مستقیماً به‌عنوان آرگومان اول می‌گیرد (`lseq 1 to 5`، نه `lseq from 1 to 5`).
- **گرد کردن اعداد اعشاری**: مثل همه‌ی محاسبات اعشاری استاندارد IEEE 754، گام‌های کسری می‌توانند اختلاف‌های گرد کردن بسیار کوچکی انباشته کنند؛ وقتی به مقادیر اعشاری دقیق نیاز دارید، `lseq` صحیح را که داخل `lmap` مقیاس شده باشد ترجیح دهید.
