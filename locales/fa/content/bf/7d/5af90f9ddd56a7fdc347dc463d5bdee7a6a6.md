# مقدمه

یک نوع مشتق، از [مفهوم نوع مشتق][concept-derived-types]، می‌تواند علاوه بر داده، رویه هم در خود نگه دارد.
رویه‌ای که به یک نوع تعلق دارد، «رویه‌ی متصل به نوع» نامیده می‌شود؛ کمابیش همان چیزی که در Python، Java یا C++ به آن متد می‌گوییم.

## اتصال یک رویه به یک نوع

نوع، رویه‌هایش را بعد از یک خط `contains` و درون تعریف نوع فهرست می‌کند.
خود رویه‌ها مثل همیشه و بعد از `contains` خود ماژول نوشته می‌شوند:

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

هر خط `procedure` یک «اتصال» است.
`procedure :: increment` زیرروال `increment` را با اسم خودش متصل می‌کند.
`procedure :: total => counter_total` تابع `counter_total` را با اسم `total` متصل می‌کند.

## شیءِ ارسال‌شده: `class`

اولین آرگومان هر رویه‌ی متصل، مقداری است که رویه روی آن فراخوانی می‌شود، یعنی «شیءِ ارسال‌شده».
این آرگومان با `class(counter)` اعلان می‌شود، نه با `type(counter)`: استفاده از `type` خطای کامپایل می‌دهد.
`class` انواعی را هم می‌پذیرد که روی `counter` ساخته شده‌اند، که این مفهوم به آن نمی‌پردازد؛ فعلاً برای شیءِ ارسال‌شده همیشه از `class` استفاده کنید.

اسم `self` فقط یک قرارداد است، مثل Python؛ `this` هم، مثل Java و C++، رایج است.
زیرروالی که شیء را تغییر می‌دهد آن را `intent(inout)` اعلان می‌کند و زیرروالی که فقط آن را می‌خواند `intent(in)`.

## فراخوانی یک رویه‌ی متصل به نوع

رویه‌ی متصل به نوع با `%` فراخوانی می‌شود، مثل یک مؤلفه.
شیءِ ارسال‌شده در فهرست آرگومان‌ها نیست: همان مقدار پیش از `%` است.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

یک تابع به پرانتزهایش نیاز دارد، حتی بدون آرگومان: `c%total` خطای کامپایل است.

بقیه‌ی آرگومان‌ها مثل همیشه داخل پرانتز می‌آیند.
با اتصال `procedure :: add` برای این زیرروال:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` عدد ۵ را به `c%count` اضافه می‌کند.

یک آرگومان می‌تواند مقدار دیگری از همان نوع هم باشد، که با `class(counter)` یا `type(counter)` اعلان می‌شود:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

با اتصال `procedure :: same_count`، `a%same_count(b)` مقدار `a` را با `b` مقایسه می‌کند.

## مؤلفه‌های خصوصی

مؤلفه‌ای که `private` اعلان شود فقط توسط کدِ درون ماژول خودِ نوع قابل استفاده است:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

بیرون ماژول، `c%count` دیگر خطای کامپایل است؛ پس تنها راه تغییر شمارنده عبور از `increment` و `add` است و تنها راه خواندنش `total`.
این کار به رویه‌های ماژول اجازه می‌دهد تصمیم بگیرند شمارنده چطور می‌تواند تغییر کند: مثلاً `add` می‌تواند یک عدد منفی را نادیده بگیرد.

سازنده‌ی ساختار بیرون از ماژول نمی‌تواند برای یک مؤلفه‌ی خصوصی مقدار بگیرد.
به همین دلیل ماژول معمولاً تابعی فراهم می‌کند که یک مقدار تازه می‌سازد.
این تابع یک تابع معمولی ماژول است، نه یک اتصال، چون هنوز مقداری نیست که رویش فراخوانی شود:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
