# Вступ

Новий похідний тип може *розширювати* наявний: він починає з усіх компонентів і привʼязаних до типу процедур наявного типу та може додати власні.
Саме це в Python, Java і C++ називають успадкуванням.

## Розширення типу

Атрибут `extends` називає тип, який ми розширюємо, тобто *батьківський тип*:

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

У `bird` є два компоненти, `name` з `animal` і власний `can_fly`, а також привʼязка від `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Процедура, привʼязана до `animal`, приймає переданий обʼєкт, оголошений як `class(animal)`.
Як зазначає [концепція процедур, привʼязаних до типу][concept-type-bound-procedures], `class` також приймає типи, побудовані на `animal`, тож та сама процедура `describe` працює і для `bird`.

Розширений тип може також додавати власні привʼязки, наприклад `procedure :: fly` у `bird`.
Тоді лише `bird` і типи, що його розширюють, мають `fly`.

## Перевизначення привʼязки

Розширений тип може замінити успадковану процедуру власною, привʼязавши нову процедуру під тією самою назвою:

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

Нова процедура повинна приймати ті самі аргументи, що й процедура, яку вона перевизначає, з тими самими назвами, типами й атрибутами intent, і повертати результат того самого типу.
Змінюється лише переданий обʼєкт, з `class(animal)` на `class(bird)`, щоб нова процедура могла використовувати компоненти, які додає `bird`.

Тепер `polly%describe()` дорівнює `"Polly is a bird that flies"`, тоді як будь-яка інша тварина все ще описується як `"... is an animal"`.

## Поліморфізм

Фіктивний аргумент, оголошений як `class(animal)`, приймає `animal` або будь-який тип, що його розширює.
Коли процедура викликає привʼязку для такого аргументу, виконується привʼязка, що належить власному типу фактичного аргументу:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Якщо маємо птаха `polly` і `animal` на імʼя Rex, то `introduce(polly, rex)` викликає `bird_describe` для першого аргументу й `describe` для другого:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Той самий код працює по-різному для різних типів: це називають *поліморфізмом*.

## Абстрактні типи та відкладені привʼязки

Іноді батьківський тип є лише шаблоном, а кожна тварина повинна бути конкретним видом тварини з власним звуком.
Тип, позначений `abstract`, не може мати власних значень: тоді `type(animal) :: a` є помилкою компіляції.
Він може оголосити відкладену привʼязку з `deferred`: у неї немає процедури, лише *інтерфейс*: аргументи й результат, які повинна мати процедура кожного розширення.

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

Блок `abstract interface` описує процедуру без тіла.
Він називає інтерфейс, тут `sound_interface`, на який посилається `procedure(...)` у привʼязці.
Рядок `import :: animal` дає інтерфейсу змогу використовувати тип `animal`, визначений поза блоком.

Тоді кожен тип, що розширює `animal`, повинен перевизначити `sound`, інакше буде помилка компіляції:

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
