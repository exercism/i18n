# مقدمه

یک «نوع مشتق» تازه می‌تواند نوع موجود را گسترش دهد: با همه‌ی مؤلفه‌ها و روال‌های مقید به نوعِ آن شروع می‌کند و می‌تواند مؤلفه‌ها و روال‌های بیشتری از خودش اضافه کند.
این همان کاری است که Python، Java و C++ به آن «وراثت» می‌گویند.

## گسترش یک نوع

ویژگی `extends` نام نوعی را مشخص می‌کند که باید گسترش یابد، یعنی «نوع والد»:

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

یک `bird` دو مؤلفه دارد: `name` از `animal` و `can_fly` خودش. اتصال `animal` را هم دارد:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

روالی که به `animal` مقید شده است، یک شیء ارسالی می‌گیرد که با `class(animal)` اعلام شده است.
همان‌طور که [مفهوم روال‌های مقید به نوع][concept-type-bound-procedures] می‌گوید، `class` انواعی را هم می‌پذیرد که بر پایه‌ی `animal` ساخته شده‌اند، بنابراین همان `describe` برای یک `bird` هم کار می‌کند.

یک نوع گسترش‌یافته می‌تواند اتصال‌های خودش را هم اضافه کند، مثل `procedure :: fly` در `bird`.
در این صورت فقط `bird` و انواعی که آن را گسترش می‌دهند `fly` دارند.

## بازنویسی یک اتصال

یک نوع گسترش‌یافته می‌تواند با مقید کردن یک روال تازه با همان اسم، روال به‌ارث‌رسیده را با روال خودش جایگزین کند:

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

روال تازه باید همان آرگومان‌های روالی را بگیرد که بازنویسی می‌کند، با همان اسم‌ها، نوع‌ها و نحوه‌ی ورود و خروج داده‌ها، و همان نوع نتیجه را برگرداند.
فقط شیء ارسالی عوض می‌شود، از `class(animal)` به `class(bird)`، تا روال تازه بتواند از مؤلفه‌هایی استفاده کند که `bird` اضافه می‌کند.

حالا `polly%describe()` برابر است با `"Polly is a bird that flies"`، در حالی که هر جانور دیگری هنوز به صورت `"... is an animal"` توصیف می‌شود.

## چندریختی

یک آرگومان صوری که با `class(animal)` اعلام شده است، یک `animal` یا هر نوعی را می‌پذیرد که آن را گسترش دهد.
وقتی یک روال روی چنین آرگومانی یک اتصال را فراخوانی می‌کند، اتصالِ نوعِ خودِ آرگومان واقعی اجرا می‌شود:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

با در نظر گرفتن پرنده‌ی `polly` و یک `animal` به اسم Rex، فراخوانی `introduce(polly, rex)` برای اولی `bird_describe` و برای دومی `describe` را صدا می‌زند:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

همین کد برای نوع‌های مختلف به شکل‌های مختلف کار می‌کند: به این «چندریختی» می‌گویند.

## انواع انتزاعی و اتصال‌های معوق

گاهی نوع والد فقط یک الگو است و هر جانور باید گونه‌ی مشخصی از جانور باشد، هر کدام با صدای خودش.
یک نوع `abstract` نمی‌تواند مقدار مخصوص خودش داشته باشد: در این صورت `type(animal) :: a` یک خطای کامپایل است.
می‌تواند یک اتصال `deferred` اعلام کند که روالی ندارد و فقط یک «رابط» دارد: آرگومان‌ها و نتیجه‌ای که روالِ هر گسترشی باید داشته باشد.

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

بلوک `abstract interface` روال را بدون بدنه توصیف می‌کند.
اسم رابط را مشخص می‌کند، اینجا `sound_interface`، که `procedure(...)`ِ اتصال به آن اشاره دارد.
خط `import :: animal` به رابط اجازه می‌دهد از نوع `animal` استفاده کند که بیرون از بلوک تعریف شده است.

در این صورت هر نوعی که `animal` را گسترش می‌دهد باید `sound` را بازنویسی کند، وگرنه خطای کامپایل رخ می‌دهد:

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
