# مقدمة

## الجمل الشرطية

### عوامل المقارنة

تحتوي Fortran على ستة عوامل مقارنة، تقارن بين عددين وتُعطي نتيجة من النوع `logical`، من [مفهوم القيم المنطقية][concept-booleans]:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

«لا يساوي» يُكتب `/=`, وليس `!=` كما في كثير من اللغات الأخرى: ففي Fortran، تبدأ `!` تعليقًا.

عندما تجمع المقارنة بين `integer` و`double precision`، يُحوَّل العدد الصحيح أولًا، كما في العمليات الحسابية في [مفهوم الأعداد][concept-numbers].

نادرًا ما تكون نتائج حسابات `double precision` دقيقة، لذا لا تقارنها باستخدام `==`. بدلًا من ذلك، تحقق من أن الفرق بينها أصغر من عدد صغير يُسمى *السماحية*، مثل `1.0d-9`، وهو 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

تُطبَّق المقارنات بعد العمليات الحسابية، وقبل العوامل المنطقية مثل `.and.` و`.or.`، لذا لا تحتاج هذه المقارنات إلى أقواس:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

لا يمكن تسلسل المقارنات: فالتعبير `1 <= n <= 5` خطأ في التصريف، ولا يظهر داخل `if` إلا بالرسالة `Syntax error in IF-expression`. اكتب `1 <= n .and. n <= 5` بدلًا من ذلك.

### بناء `if`

لا يُنفّذ بناء `if` كتلة من العبارات إلا عندما يكون الشرط صحيحًا. يُوضع الشرط دائمًا بين أقواس هلالية، ويليه `then`. ويجب أن يكون من النوع `logical`: فالتعبير `if (n)`، حيث `n` من النوع `integer`، خطأ في التصريف.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

تختبر كتل `else if` شروطًا إضافية، وتُنفّذ كتلة `else` عندما لا يكون أي منها صحيحًا. وتختبر Fortran الشروط من الأعلى إلى الأسفل، ولا تُنفّذ إلا كتلة أول شرط يكون صحيحًا.

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

في الدالة، تأكد من أن كل مسار يُسنِد النتيجة. وإلا فقد تُرجع الدالة قيمة بلا معنى.

### عبارة `if`

للعبارة الواحدة صيغة من سطر واحد، بدون `then` أو `end if`:

```fortran
if (n < 0) n = 0
```

ولا يمكن أن تحتوي على `else`.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
