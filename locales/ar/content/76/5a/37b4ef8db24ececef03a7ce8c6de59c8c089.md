# مقدمة

## فضاءات الأسماء

افتراضيًا، تعيش الإجراءات والمتغيرات العليا في Tcl داخل فضاء الأسماء العام (`::`).
ومع نمو البرامج، يصبح وضع كل شيء في `::` عرضة لتعارض الأسماء.
تجمّع فضاءات الأسماء الأوامر والمتغيرات المرتبطة في نطاقات منفصلة، تمامًا مثل الوحدات أو الحزم في لغات أخرى.

### إنشاء فضاء أسماء (`namespace eval`)

استخدم `namespace eval name script` لإنشاء فضاء أسماء (إن لم يكن موجودًا بالفعل) وتقييم `script` داخله:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

داخل `namespace eval`، يعرّف `proc` أوامر في فضاء الأسماء هذا بدلًا من `::`.
وخارج فضاء الأسماء، تستدعي الأمر بتأهيل اسمه بـ `::`، مثل `math::double` أو `::math::double`.
وإذا استدعيت `namespace eval` مرة أخرى بالاسم نفسه، يعيد Tcl فتح فضاء الأسماء الموجود ويقيّم السكربت الجديد داخله.

### متغيرات فضاء الأسماء (`variable`)

استخدم `variable` داخل `namespace eval` للإعلان عن متغير تابع لفضاء الأسماء، واستخدم `variable` داخل `proc` للربط بذلك المتغير:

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

داخل `proc`، يربط `variable value` الاسم المحلي `value` بـ `counter::value`، أي المتغير الموجود في فضاء الأسماء الذي عُرّف فيه الإجراء، وليس فضاء أسماء المستدعي.

### تصدير الأوامر ومجموعات الأوامر

بدلًا من إجبار المستدعين على كتابة `math::double` أو `counter::next`، يمكنك كشف فضاء الأسماء كأمر واحد له أوامر فرعية (تمامًا مثل `string` أو `dict`) باستخدام `namespace export` و `namespace ensemble create`:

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

لا تصبح إلا الأوامر المصدَّرة أوامر فرعية في مجموعة أوامر `math`؛ أما `helper` فيبقى خاصًا بفضاء الأسماء (`math::helper`).
ويمكنك سرد عدة أوامر في `namespace export` أو تمرير `*` لتصدير كل الأوامر في فضاء الأسماء.

### الاستيراد وفضاء الأسماء الحالي

يمكنك أيضًا جلب الأوامر المصدَّرة من فضاء أسماء آخر مباشرة إلى النطاق الحالي باستخدام `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

داخل فضاء أسماء أو إجراء، ستحصل من `namespace current` على الاسم المؤهل بالكامل لفضاء الأسماء الحالي (مثل `::math` أو `::`).
