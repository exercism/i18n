# نبذة

يمكن للإجراء أن يأخذ إجراءً آخر وسيطًا وأن يستدعيه.
وهذا يتيح للإجراء الواحد أن ينجز مهمة بطرق كثيرة: أن يطبّق أي دالة على كل عنصر في مصفوفة، أو يحصي العناصر التي تجتاز أي اختبار، أو يجد المساحة تحت أي منحنى.

تعتبر لغات مثل Python وJavaScript وJulia الدوال قيمًا، يمكن تخزينها في متغيرات، وإرجاعها من دوال أخرى، وكتابتها في الحال كدوال مجهولة أو دوال لامبدا.
أما Fortran فهي أكثر محدودية:

- يمكن تمرير إجراء كوسيط، وهذا ما يغطيه هذا المفهوم؛
- لا توجد دوال مجهولة ولا دوال لامبدا، لذا يجب كتابة كل إجراء يُمرَّر وتسميته بالطريقة المعتادة؛
- لا يمكن للإجراء أن يُرجع إجراءً آخر، وأقرب شيء إلى متغير يحمل إجراءً هو *مؤشر الإجراء*، وهو ما لا يغطيه هذا المنهج.

وهذا يجعل الوسائط من نوع إجراء في Fortran أقرب إلى مؤشرات الدوال في C منها إلى دوال Python.

## تمرير إجراء

إليك دالة تطبّق دالة أخرى، `f`، على كل عنصر في مصفوفة، على غرار `map` في Python وJavaScript:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

يُصرَّح عن الوسيط `f` بكتلة `interface`.
تعيد الكتلة كتابة السطر الأول وتصريحات دالة، دون جسمها: فهي تحدد نوع الدالة الذي يجب أن يكون عليه `f`، وهو هنا دالة تأخذ `integer` وتُرجع `integer`.
وداخل `apply_to_all`، يُستدعى `f` كأي دالة أخرى.

يمرر المستدعي اسم دالة، دون أقواس هلالية أو وسائط:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

يتحقق المترجم من أن الدالة الممررة تطابق الواجهة: وسائطها، وأنواعها واتجاهاتها، ونوع نتيجتها.
وعدم التطابق خطأ ترجمة، مثل `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

يمكن تمرير الإجراءات الفرعية بالطريقة نفسها، مع `subroutine` في كتلة الواجهة.

## الواجهات المجردة

سرعان ما يصبح كتابة كتلة الواجهة لكل وسيط من نوع إجراء أمرًا متكررًا.
*الواجهة المجردة*، التي تُصرَّح مرة واحدة في الوحدة قبل `contains`، تمنح الواجهة اسمًا:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

الاسمان `int_function` و`int_test` اسمان لواجهتين، لا لدالتين فعليتين.
ثم يصرّح تعريف `procedure` عن وسيط بتلك الواجهة:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test` تعني الشيء نفسه الذي تعنيه كتلة واجهة لـ `test`، لكنها أقصر، ويمكن مشاركة هذا التعريف بين كل الإجراءات التي تأخذ اختبارًا.

## مثال: التكامل العددي

الوسائط من نوع إجراء نمط قديم وشائع في الكود العلمي، الذي كثيرًا ما يحتاج إلى حساب يصلح لأي دالة.
تجد قاعدة شبه المنحرف المساحة تحت المنحنى تقريبًا، بجمع مساحات أشباه منحرفات رفيعة:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## وسائط اختيارية من نوع إجراء

يمكن أن يكون الوسيط من نوع إجراء `optional`، كما في [مفهوم الوسائط الاختيارية][concept-optional-arguments]، وتخبر `present` ما إذا كان قد مُرّر:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## وسائط من نوع إجراء نقي

الإجراء النقي، من [مفهوم الإجراءات العنصرية][concept-elemental-procedures]، لا يجوز له أن يستدعي إلا إجراءات نقية، ويشمل ذلك وسائطه من نوع إجراء.
لذا يجب أن تنص الواجهة على `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

الإجراء النقي الذي يكون أحد وسائطه مصرَّحًا عنه بـ `procedure(int_function)` ينتج خطأ ترجمة، `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
كما أن تمرير دالة غير نقية حيث تنص الواجهة على `pure` يُعد عدم تطابق في الواجهة.

## ما يمكن تمريره

- أي إجراء في وحدة، سواء كان دالة أم إجراءً فرعيًا، ما دام يطابق الواجهة.
- لا يمكن تمرير إجراء عنصري تكتبه أنت: فهو ينتج خطأ ترجمة، `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  اكتب دالة غير عنصرية، أو دالة نقية، لتمررها بدلًا منه.
- لا يمكن تمرير سوى بعض الدوال المدمجة، وذلك فقط بعد تصريح `intrinsic`، مثل `intrinsic :: dsqrt` في الإجراء المستدعي.
  يجب أن يكون الاسم الممرَّر اسمًا *محددًا* لنوع واحد: `sqrt` تمرر الجذر التربيعي لـ `real` الافتراضي، لذا فمن أجل `double precision` يكون `dsqrt`، ومن أجل القيمة المطلقة لـ `integer` يكون `iabs`.
  لا يمكن تمرير كثير من الدوال المدمجة، مثل `max` و`min`، إطلاقًا: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  عادة ما يكون الأبسط أن تلف الدالة المدمجة داخل دالة من إنشائك، ثم تمرر تلك الدالة.

### الإجراءات الداخلية

يمكن أن يحتوي الإجراء على إجراءات خاصة به، بين عبارة `contains` وعبارة `end` الخاصة بالإجراء نفسه.
تستطيع هذه *الإجراءات الداخلية* استخدام متغيرات الإجراء الذي يحتويها، ومنذ Fortran 2008 يمكن تمريرها كوسائط:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

يستخدم `times_factor` الوسيط `factor` في `scaled_sum`، وهذا أقرب ما تصل إليه Fortran إلى الإغلاق.
لكن GFortran يبني مثل هذه الاستدعاءات بقطع صغيرة من الكود على المكدس، ويحذر الرابط من أن البرنامج `requires executable stack`.
ترفض بعض الأنظمة تشغيل مثل هذه البرامج، لذا استخدم الإجراءات الداخلية كوسائط بحذر.

## قراءات إضافية

- [Fortran-lang: الإجراءات][ref-fortran-organising-code]
- [Intel Fortran: الواجهات المجردة][web-intel-abstract-interface]
- [Intel Fortran: تصريح `PROCEDURE`][web-intel-procedure]
- [ويكيبيديا: الدالة عالية الرتبة][wiki-higher-order-function]
- [ويكيبيديا: قاعدة شبه المنحرف][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
