# درباره

یک رویه می‌تواند رویه‌ی دیگری را به عنوان آرگومان بگیرد و آن را فراخوانی کند.
این کار به یک رویه اجازه می‌دهد تا یک وظیفه را به روش‌های گوناگون انجام دهد: هر تابعی را روی همه‌ی عناصر یک آرایه اعمال کند، عناصری را که از هر تستی عبور می‌کنند بشمارد، یا مساحت زیر هر منحنی را پیدا کند.

زبان‌هایی مانند Python، JavaScript و Julia با توابع مانند مقدارها رفتار می‌کنند؛ یعنی می‌توان آن‌ها را در متغیرها ذخیره کرد، از توابع دیگر بازگرداند و همان‌جا به صورت تابع‌های بی‌نام، یا لامبدا، نوشت.
Fortran محدودتر است:

- یک رویه را می‌توان به عنوان آرگومان پاس داد، که این مفهوم به همین موضوع می‌پردازد؛
- تابع بی‌نام یا لامبدایی وجود ندارد، پس هر رویه‌ای که پاس داده می‌شود باید به روش معمول نوشته و نام‌گذاری شود؛
- یک رویه نمی‌تواند رویه‌ی دیگری را بازگرداند، و نزدیک‌ترین چیز به متغیری که یک رویه را نگه می‌دارد، *اشاره‌گر رویه* است که در این برنامه‌ی درسی پوشش داده نمی‌شود.

این باعث می‌شود آرگومان‌های رویه در Fortran به اشاره‌گرهای تابع در C نزدیک‌تر باشند تا به تابع‌های Python.

## پاس دادن یک رویه

در اینجا تابعی هست که تابع دیگری، `f`، را روی هر عنصر یک آرایه اعمال می‌کند، تقریباً همان‌طور که `map` در Python و JavaScript انجام می‌دهد:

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

آرگومان `f` با یک بلوک `interface` اعلام می‌شود.
این بلوک، خط اول و اعلان‌های یک تابع را بدون بدنه‌اش تکرار می‌کند: یعنی می‌گوید `f` باید چه نوع تابعی باشد، که در اینجا تابعی است که یک `integer` می‌گیرد و یک `integer` برمی‌گرداند.
درون `apply_to_all`، تابع `f` مانند هر تابع دیگری فراخوانی می‌شود.

فراخوان، اسم یک تابع را بدون پرانتز یا آرگومان پاس می‌دهد:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

کامپایلر بررسی می‌کند که تابع پاس‌داده‌شده با واسط مطابقت داشته باشد: آرگومان‌هایش، نوع‌ها و `intent` آن‌ها، و نوع نتیجه‌اش.
عدم تطابق یک خطای کامپایل است، مانند `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

زیربرنامه‌ها هم به همین شکل پاس داده می‌شوند، با یک `subroutine` در بلوک واسط.

## واسط‌های انتزاعی

نوشتن بلوک واسط برای هر آرگومان رویه به‌زودی تکراری می‌شود.
یک *واسط انتزاعی* که یک بار در ماژول و پیش از `contains` اعلام می‌شود، به واسط یک اسم می‌دهد:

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

اسم‌های `int_function` و `int_test`، اسم واسط‌ها هستند، نه تابع‌های واقعی.
سپس یک اعلان `procedure` آرگومانی با آن واسط اعلام می‌کند:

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

`procedure(int_test) :: test` همان معنای یک بلوک واسط برای `test` را دارد، اما کوتاه‌تر است و هر رویه‌ای که یک تست می‌گیرد می‌تواند آن را به اشتراک بگذارد.

## یک نمونه: انتگرال‌گیری عددی

آرگومان‌های رویه الگویی قدیمی و رایج در کد علمی هستند، که اغلب به محاسبه‌ای نیاز دارد که برای هر تابعی کار کند.
قاعده‌ی ذوزنقه مساحت زیر یک منحنی را به‌طور تقریبی، با جمع زدن مساحت ذوزنقه‌های باریک پیدا می‌کند:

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

## آرگومان‌های اختیاری رویه

یک آرگومان رویه می‌تواند `optional` باشد، همان‌طور که در [مفهوم آرگومان‌های اختیاری][concept-optional-arguments] آمده، و `present` می‌گوید که آیا داده شده است یا نه:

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

## آرگومان‌های رویه‌ی خالص

یک رویه‌ی خالص، از [مفهوم رویه‌های عنصری][concept-elemental-procedures]، فقط می‌تواند رویه‌های خالص را فراخوانی کند، و این شامل آرگومان‌های رویه‌اش هم می‌شود.
پس واسط باید `pure` را ذکر کند:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

یک رویه‌ی خالص که آرگومانی با اعلان `procedure(int_function)` دارد، خطای کامپایل است: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
و پاس دادن تابعی که خالص نیست، جایی که واسط `pure` را می‌گوید، عدم تطابق واسط است.

## آنچه می‌توان پاس داد

- هر رویه‌ای در یک ماژول، چه تابع چه زیربرنامه، به شرط آن‌که با واسط مطابقت داشته باشد.
- رویه‌ی عنصری‌ای که خودتان می‌نویسید را نمی‌توان پاس داد: خطای کامپایل است، `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  به جای آن تابعی را که عنصری نیست، یا تابعی خالص را، برای پاس دادن بنویسید.
- فقط برخی تابع‌های درون‌ساخت را می‌توان پاس داد، و آن هم فقط پس از یک اعلان `intrinsic`، مانند `intrinsic :: dsqrt` در رویه‌ی فراخوان.
  اسمی که پاس داده می‌شود باید یک اسم *خاص* باشد، برای یک نوع: `sqrt` جذر یک `real` پیش‌فرض را پاس می‌دهد، پس برای `double precision` معادل آن `dsqrt` است، و برای قدر مطلق یک `integer` معادل آن `iabs`.
  بسیاری از تابع‌های درون‌ساخت، مانند `max` و `min`، اصلاً قابل پاس دادن نیستند: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  معمولاً ساده‌تر است که تابع درون‌ساخت را در تابعی از خودتان بپیچید و همان را پاس دهید.

### رویه‌های داخلی

یک رویه می‌تواند رویه‌های خودش را درون خود داشته باشد، بین یک دستور `contains` و دستور `end` خود آن رویه.
این *رویه‌های داخلی* می‌توانند از متغیرهای رویه‌ای که آن‌ها را در بر گرفته استفاده کنند، و از Fortran 2008 به بعد می‌توان آن‌ها را به عنوان آرگومان پاس داد:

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

`times_factor` از `factor` استفاده می‌کند، که آرگومانی از `scaled_sum` است، و این نزدیک‌ترین چیزی است که Fortran به یک بستار می‌رسد.
اما GFortran چنین فراخوانی‌هایی را با تکه‌های کوچکی از کد روی پشته می‌سازد، و پیونددهنده هشدار می‌دهد که برنامه `requires executable stack`.
برخی سامانه‌ها از اجرای چنین برنامه‌هایی خودداری می‌کنند، پس رویه‌های داخلی را با احتیاط به عنوان آرگومان به کار ببرید.

## مطالعه‌ی بیشتر

- [Fortran-lang: رویه‌ها][ref-fortran-organising-code]
- [Intel Fortran: واسط‌های انتزاعی][web-intel-abstract-interface]
- [Intel Fortran: اعلان `PROCEDURE`][web-intel-procedure]
- [Wikipedia: تابع مرتبه‌بالا][wiki-higher-order-function]
- [Wikipedia: قاعده‌ی ذوزنقه][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
