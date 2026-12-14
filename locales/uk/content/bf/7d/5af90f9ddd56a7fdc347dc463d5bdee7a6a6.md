# Вступ

Похідний тип із [концепції похідних типів][concept-derived-types] може містити як дані, так і процедури.
Процедуру, що належить типу, називають *процедурою, привʼязаною до типу*, багато в чому подібно до методу в Python, Java чи C++.

## Привʼязування процедури до типу

Тип перелічує свої процедури після рядка `contains` всередині визначення типу.
Самі процедури записують як зазвичай, після власного `contains` модуля:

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

Кожен рядок `procedure` є *привʼязкою*.
`procedure :: increment` привʼязує підпрограму `increment` під її власною назвою.
`procedure :: total => counter_total` привʼязує функцію `counter_total` під назвою `total`.

## Переданий обʼєкт: `class`

Перший аргумент кожної привʼязаної процедури - це значення, для якого викликають процедуру, *переданий обʼєкт*.
Його оголошують через `class(counter)`, а не `type(counter)`: використання `type` спричиняє помилку компіляції.
`class` також приймає типи, побудовані на основі `counter`; ця концепція їх не розглядає. Поки що для переданого обʼєкта завжди використовуймо `class`.

Назва `self` - лише домовленість, як у Python; `this`, як у Java і C++, теж часто використовують.
Підпрограма, яка змінює обʼєкт, оголошує його як `intent(inout)`, а та, що лише читає, - як `intent(in)`.

## Виклик процедури, привʼязаної до типу

Процедуру, привʼязану до типу, викликають через `%`, як компонент.
Переданий обʼєкт не входить до списку аргументів: це значення перед `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Функція потребує своїх дужок, навіть коли аргументів немає: `c%total` спричиняє помилку компіляції.

Інші аргументи записують у дужках, як зазвичай.
З привʼязкою `procedure :: add` для цієї підпрограми:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` додає 5 до `c%count`.

Аргументом також може бути інше значення того самого типу, оголошене через `class(counter)` або `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

З привʼязкою `procedure :: same_count` виклик `a%same_count(b)` порівнює `a` з `b`.

## Приватні компоненти

Компонент, оголошений `private`, може використовувати лише код у власному модулі типу:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Поза модулем `c%count` тепер спричиняє помилку компіляції, тому змінити лічильник можна тільки через `increment` і `add`, а прочитати його - тільки через `total`.
Це дає процедурам модуля змогу вирішувати, як може змінюватися лічильник: наприклад, `add` міг би ігнорувати відʼємне число.

Конструктору структури не можна передати значення для приватного компонента поза модулем.
Тому модуль зазвичай надає функцію, яка створює нове значення.
Це звичайна функція модуля, а не привʼязка, адже ще немає значення, для якого її викликати:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
