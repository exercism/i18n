# Про

Процедура може приймати іншу процедуру як аргумент і викликати її.
Це дає змогу одній процедурі виконувати роботу багатьма способами: застосовувати будь-яку функцію до кожного елемента масиву, лічити елементи, які проходять будь-яку перевірку, або знаходити площу під будь-якою кривою.

Мови, як-от Python, JavaScript і Julia, трактують функції як значення, які можна зберігати у змінних, повертати з інших функцій і записувати на місці як анонімні функції, або лямбди.
Fortran має більше обмежень:

- процедуру можна передати як аргумент, і саме це охоплює ця концепція;
- анонімних функцій і лямбд немає, тому кожну передану процедуру треба написати й назвати звичайним чином;
- процедура не може повертати іншу процедуру, а найближчим аналогом змінної, що зберігає процедуру, є *вказівник на процедуру*, який цей силабус не охоплює.

Через це аргументи-процедури у Fortran ближчі до вказівників на функції в C, ніж до функцій у Python.

## Передавання процедури

Ось функція, яка застосовує іншу функцію `f` до кожного елемента масиву, подібно до того, як `map` робить це в Python і JavaScript:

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

Аргумент `f` оголошено за допомогою блоку `interface`.
Блок повторює перший рядок і оголошення функції, але без її тіла: він описує, якою має бути функція `f`, тут такою, що приймає `integer` і повертає `integer`.
Усередині `apply_to_all` функцію `f` викликають так само, як будь-яку іншу функцію.

Код, який викликає, передає імʼя функції без дужок і аргументів:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

Компілятор перевіряє, чи передана функція відповідає інтерфейсу: її аргументи, їхні типи й intent, а також тип її результату.
Невідповідність спричиняє помилку компіляції, наприклад `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Підпрограми можна передавати так само, указавши `subroutine` в блоці інтерфейсу.

## Абстрактні інтерфейси

Якщо виписувати блок інтерфейсу для кожного аргументу-процедури, невдовзі це починає повторюватися.
*Абстрактний інтерфейс*, оголошений один раз у модулі перед `contains`, дає інтерфейсу імʼя:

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

Імена `int_function` та `int_test` належать інтерфейсам, а не справжнім функціям.
Далі оголошення `procedure` задає аргумент із цим інтерфейсом:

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

`procedure(int_test) :: test` означає те саме, що блок інтерфейсу для `test`, але коротше, і його може спільно використовувати кожна процедура, що приймає тест.

## Приклад: чисельне інтегрування

Аргументи-процедури є давнім і поширеним прийомом у науковому коді, якому часто потрібне обчислення, що працює для будь-якої функції.
Метод трапецій наближено знаходить площу під кривою, додаючи площі тонких трапецій:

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

## Необовʼязкові аргументи-процедури

Аргумент-процедура може бути `optional`, як у концепції [Необовʼязкові аргументи][concept-optional-arguments], а `present` повідомляє, чи його було надано:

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

## Чисті процедури як аргументи

Чиста процедура з концепції [Елементарні процедури][concept-elemental-procedures] може викликати лише чисті процедури, і це стосується також її аргументів-процедур.
Тому інтерфейс має містити `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Чиста процедура з аргументом, оголошеним як `procedure(int_function)`, спричиняє помилку компіляції: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
А передавання функції, яка не є чистою, туди, де інтерфейс вимагає `pure`, є невідповідністю інтерфейсу.

## Що можна передавати

- Будь-яку процедуру в модулі, функцію чи підпрограму, якщо вона відповідає інтерфейсу.
- Елементарну процедуру, яку ми напишемо, передати не можна: це помилка компіляції, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Натомість напишімо функцію, яка не є елементарною, або чисту функцію.
- Передавати можна лише деякі вбудовані функції, і лише після оголошення `intrinsic`, наприклад `intrinsic :: dsqrt` у процедурі, що викликає.
  Передане імʼя має бути конкретним іменем для одного типу: `sqrt` передає квадратний корінь для типового `real`, тому для `double precision` це `dsqrt`, а для абсолютного значення цілого числа це `iabs`.
  Багато вбудованих функцій, як-от `max` і `min`, узагалі не можна передати: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Зазвичай простіше обгорнути вбудовану функцію у власну функцію й передати її.

### Внутрішні процедури

Процедура може містити власні процедури між інструкцією `contains` і власною інструкцією `end`.
Ці *внутрішні процедури* можуть використовувати змінні процедури, яка їх містить, а від Fortran 2008 їх можна передавати як аргументи:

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

`times_factor` використовує `factor`, аргумент `scaled_sum`; це найближче, що Fortran має до замикання.
Але GFortran будує такі виклики за допомогою невеликих фрагментів коду на стеку, і компонувальник попереджає, що програма `requires executable stack`.
Деякі системи відмовляються запускати такі програми, тому використовуймо внутрішні процедури як аргументи обережно.

## Додаткові матеріали

- [Fortran-lang: Процедури][ref-fortran-organising-code]
- [Intel Fortran: Абстрактні інтерфейси][web-intel-abstract-interface]
- [Intel Fortran: оголошення `PROCEDURE`][web-intel-procedure]
- [Вікіпедія: функція вищого порядку][wiki-higher-order-function]
- [Вікіпедія: метод трапецій][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
