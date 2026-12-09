# دوال لامدا و`apply`

في Tcl، لا تحتاج دائمًا إلى تعريف `proc` باسم لتحويل قصير أو دالة مقارنة. يمكنك تمثيل دالة مجهولة (أي **لامدا**) على هيئة مصفوفة واستدعاؤها باستخدام `apply`.

## تعريف دوال لامدا واستدعاؤها (`apply`)

دالة لامدا هي مصفوفة من عنصرين `{argList body}`، و`apply lambda ?arg ...?` ينفّذها بالوسائط المعطاة:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

وكما هو الحال مع `proc`، يدعم `argList` معاملات متعددة، وقيمًا افتراضية (`{x {step 1}}`)، و`args` المتغيرة العدد:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## استخدام دوال لامدا مع `lmap` و`lfilter` و`lsort -command`

لأن دالة لامدا ليست سوى قيمة مصفوفة، يمكنك تخزينها في متغير، وتمريرها إلى إجراء، وتطبيقها داخل `lmap` أو `lfilter`:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

لفرز مصفوفة بترتيب مخصص، يقبل `lsort` خيار `-command cmdPrefix`.
**بادئة الأمر** هي أمر (وأي وسائط بادئة) يضيف إليه `lsort` العنصرين اللذين تتم مقارنتهما كوسائط إضافية.
ويجب أن يُرجع أمر المقارنة عددًا صحيحًا سالبًا إذا جاء العنصر الأول قبل الثاني، و`0` إذا تساويا، أو عددًا صحيحًا موجبًا إذا جاء الأول بعد الثاني.

مرّر `[list apply $cmp]` بوصفه بادئة الأمر للفرز باستخدام دالة لامدا:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

لاحظ أن `[list apply $byScoreDesc]` يبني بادئة أمر من عنصرين بأمان دون إقحام نصي.
