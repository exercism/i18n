# تكرار المصفوفات

تتعامل Tcl مع التكرار على المصفوفات بوصفه نمطًا عامًا قابلًا للتركيب تشترك فيه `foreach` و`lmap` و`lfilter`.
ومع `lseq` لتوليد النطاقات العددية، تتيح لك هذه الأوامر بناء المصفوفات وتحويلها وتصفيتها والمرور عليها دون الحاجة إلى عدادات فهارس يدوية أو متغيرات تجميع قابلة للتغيير.

## `foreach` متعدد المتغيرات

في صيغته العامة، يقبل `foreach` زوجًا واحدًا أو أكثر من مصفوفات المتغيرات ومصفوفات القيم قبل جسم الحلقة:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

عندما تخزّن مصفوفة سجلات مجمّعة بالتتابع (مثل أزواج المفتاح والقيمة، أو الإحداثيات، أو الجداول المسطحة)، مرّر مصفوفة من أسماء المتغيرات بين قوسين معقوفين بوصفها `varlist1`:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

إذا لم يكن طول المصفوفة مضاعفًا دقيقًا لعدد المتغيرات، فإن أي متغيرات متبقية في التكرار الأخير تُضبط على `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` متعدد المصفوفات

للمرور على مصفوفتين أو أكثر بالتزامن، ناوب بين وسائط مصفوفة المتغيرات ومصفوفة القيم قبل الجسم:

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

تُنفّذ الحلقة عددًا من التكرارات يساوي ما تتطلبه أطول مصفوفة.
تُعطي المصفوفات الأقصر `""` بمجرد نفاد عناصرها.
يمكنك أيضًا الجمع بين فكّ متغيرات متعددة والتكرار على مصفوفات متعددة في استدعاء `foreach` واحد:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## تحويل المصفوفات باستخدام `lmap`

يستخدم `lmap` الصيغة نفسها التي يستخدمها `foreach`، لكنه يُرجع مصفوفة جديدة تحتوي نتيجة جسم كل تكرار:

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

يؤدي استخدام `continue` داخل `lmap` إلى تخطي إضافة عنصر في ذلك التكرار، ويخرج `break` من الحلقة مبكرًا مع إرجاع العناصر التي جُمعت حتى الآن:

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

فضّل `lmap` على تهيئة مصفوفة فارغة واستدعاء `lappend` داخل `foreach`.
لاحظ أن `lmap` قائم على القيم ولا يعدّل مصفوفة الإدخال.

## تصفية المصفوفات باستخدام `lfilter` (Tcl 9.1)

يشترك `lfilter` (الذي أُضيف في Tcl 9.1) في صيغة الحلقة نفسها:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

يقيّم `body` في كل تكرار ويحتفظ بالعناصر التي يُرجع عندها السكربت قيمة منطقية صحيحة:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### أهم الفروق الدقيقة في `lfilter`

- **الجسم سكربت Tcl وليس تعبير `expr`**: اكتب `{expr {$n > 3}}` وليس `{$n > 3}`.
  التعبير العاري مثل `{$n > 3}` يحاول استدعاء العدد المُستبدل باسم أمر فيفشل.
- **التجميع مع تعدد المتغيرات والمصفوفات**: عندما يستخدم `lfilter` متغيرات متعددة أو مصفوفات متعددة، فإن قيمة **المتغير الأول في مصفوفة المتغيرات الأولى** فقط هي التي تُجمع في النتيجة:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` و`break`**: تمامًا كما في `lmap`، يتخطى `continue` العنصر الحالي (دون الاحتفاظ به)، ويوقف `break` التكرار مبكرًا ويُرجع العناصر المجمعة حتى الآن.

## توليد المتتاليات باستخدام `lseq` (Tcl 9.0)

يولّد `lseq` (الذي أُضيف في Tcl 9.0) مصفوفة من الأعداد (صحيحة أو عشرية) دون الحاجة إلى حلقة `for`:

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

يمكنك أيضًا تحديد خطوة باستخدام `by` أو عدد عناصر ثابت باستخدام `count`:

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

### أخطاء شائعة مع `lseq`

- **الاتجاه وإشارة الخطوة**: يتقدم `lseq 5 to 1` تلقائيًا بخطوة مقدارها `-1`، لكن إذا قدّمت خطوة `by` صريحة تكون إشارتها بعيدة عن قيمة النهاية (مثل `lseq 1 to 5 by -1`)، فإن `lseq` يُرجع مصفوفة فارغة `{}`.
- **لا توجد كلمة مفتاحية `from`**: يأخذ `lseq` الوسيط `start` مباشرة بوصفه الوسيط الأول (`lseq 1 to 5`، وليس `lseq from 1 to 5`).
- **تقريب الفاصلة العائمة**: كما هو الحال في جميع حسابات الفاصلة العائمة وفق IEEE 754، يمكن للخطوات الكسرية أن تُراكم فروق تقريب صغيرة؛ فضّل `lseq` بأعداد صحيحة مع تحجيم النتائج داخل `lmap` عندما تحتاج إلى قيم عشرية دقيقة.
