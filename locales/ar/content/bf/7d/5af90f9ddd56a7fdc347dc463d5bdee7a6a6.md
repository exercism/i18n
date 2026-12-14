# مقدمة

يمكن للنوع المشتق، من مفهوم [الأنواع المشتقة][concept-derived-types]، أن يحمل إجراءات إضافة إلى البيانات.
الإجراء الذي ينتمي إلى نوع يُسمى *إجراءً مرتبطًا بالنوع*، على غرار الطريقة في Python أو Java أو C++.

## ربط إجراء بنوع

يسرد النوع إجراءاته بعد سطر `contains`، داخل تعريف النوع.
وتُكتب الإجراءات نفسها كالمعتاد، بعد سطر `contains` الخاص بالوحدة:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

كل سطر `procedure` هو *ارتباط*.
يربط `procedure :: increment` الإجراء الفرعي `increment` باسمه نفسه.
ويربط `procedure :: total => counter_total` الدالة `counter_total` بالاسم `total`.

## الكائن الممرَّر: `class`

الوسيط الأول في كل إجراء مرتبط هو القيمة التي يُستدعى عليها الإجراء، أي *الكائن الممرَّر*.
يُعلن بـ `class(counter)` لا بـ `type(counter)`: فاستخدام `type` خطأ في التصريف.
ويقبل `class` أيضًا أنواعًا مبنية فوق `counter`، وهو ما لا يتناوله هذا المفهوم؛ فاستخدم `class` دائمًا للكائن الممرَّر في الوقت الحالي.

الاسم `self` مجرد عُرف، كما في Python؛ والاسم `this`، كما في Java وC++، شائع أيضًا.
الإجراء الفرعي الذي يغيّر الكائن يُعلنه `intent(inout)`، والذي يقرأه فقط يُعلنه `intent(in)`.

## استدعاء إجراء مرتبط بنوع

يُستدعى الإجراء المرتبط بالنوع بـ `%`، مثل المكوّن.
لا يظهر الكائن الممرَّر في قائمة الوسائط: فهو القيمة التي تسبق `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

تحتاج الدالة إلى قوسيها الهلاليين، حتى من دون وسائط: `c%total` خطأ في التصريف.

وتأتي الوسائط الأخرى بين القوسين كالمعتاد.
مع الارتباط `procedure :: add` لهذا الإجراء الفرعي:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

يضيف `call c%add(5)` العدد 5 إلى `c%count`.

ويمكن أن يكون الوسيط قيمة أخرى من النوع نفسه، معلنة بـ `class(counter)` أو `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

مع الارتباط `procedure :: same_count`، يقارن `a%same_count(b)` بين `a` و`b`.

## المكوّنات الخاصة

المكوّن المعلن `private` لا يمكن أن يستخدمه إلا الكود الموجود في وحدة النوع نفسها:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

خارج الوحدة، أصبح `c%count` خطأ في التصريف، لذا فالسبيل الوحيد لتغيير العدّ هو عبر `increment` و`add`، والسبيل الوحيد لقراءته هو `total`.
يتيح هذا لإجراءات الوحدة أن تقرر كيف يمكن أن يتغير العدّ: فقد يتجاهل `add` مثلًا عددًا سالبًا.

ولا يمكن إعطاء باني البنية قيمةً لمكوّن خاص خارج الوحدة.
لذا توفر الوحدة عادةً دالةً تبني قيمة جديدة.
وهي دالة عادية في الوحدة، لا ارتباط، لأنه لا توجد بعد قيمة تُستدعى عليها:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
