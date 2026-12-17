# Вступ

## Помилки

У Fortran немає винятків: немає `try` і `catch`, як у Python, Java та JavaScript.
Натомість процедура, яка може зазнати збою, повідомляє про те, що сталося, через аргумент *статус*, а той, хто викликає, перевіряє його після виклику.

### Аргументи статусу

Статус зазвичай є аргументом `integer, intent(out)` підпрограми.
За домовленістю `0` означає, що все минуло добре, а кожне інше значення позначає один із видів збою.

Іменовані константи, оголошені за допомогою `parameter`, як у [концепції «Основи»][concept-basics], дають кожному значенню імʼя, тож ані процедурі, ані тим, хто її викликає, не доводиться запамʼятовувати числа:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- Встановлюймо статус на кожному шляху виконання процедури, зокрема й на успішному.
- Коли процедура зазнає збою, залишаймо інші її результати без змін, як `withdraw` залишає `balance` незмінним.

Той, хто викликає, перевіряє статус після виклику й вирішує, що робити:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

Ніщо не змушує того, хто викликає, звертати увагу на статус, тож памʼятаймо перевіряти його.

### Повідомлення

Статус добре підходить програмі, якій потрібно вирішити, що робити, а людині потрібні слова.
Функція може перетворити статус на повідомлення за допомогою конструкції `select case` з [концепції «Select Case»][concept-select-case] і результату `character(len=:), allocatable` з [концепції «Рядки»][concept-strings]:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

Підпрограма може передати повідомлення назад через аргумент `character(len=:), allocatable, intent(out)`.
Коли підпрограма починає виконуватися, такий аргумент не має значення, тож перш ніж читати його або щось до нього додавати, надаймо йому значення, наприклад `""`.

### Помилки під час `read`

`read` із рядка тексту (англ. string), з [концепції «Форматування рядків»][concept-string-formatting], зупиняє програму, якщо текст не є числом.
Із `iostat=` він натомість повідомляє статус, який дорівнює `0`, якщо все минуло добре:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Зупинка програми

`error stop` одразу завершує всю програму й повідомляє про помилку:

```fortran
error stop "the account file is missing"
```

Використовуймо його лише для помилок, від яких програма не може відновитися.
Процедура, яку викликають інші, натомість має повідомляти статус і залишати рішення тому, хто викликає.

У цьому треку `error stop` завершує запуск тестів, тож жоден із наступних тестів не виконується; тести ніколи не передбачають його.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
