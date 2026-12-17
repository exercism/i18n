# Вступ

## Вибір варіанта

### Конструкція `select case`

Коли одне значення потрібно порівняти з кількома константами, конструкція `select case` часто зрозуміліша за ланцюжок блоків `else if` із концепції [Умовні конструкції][concept-conditionals]:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

Значення після `select case` називається *селектором*.
Fortran виконує блок того `case`, значення якого збігаються із селектором, а потім продовжує роботу після `end select`.

- У `case` можна перелічити кілька значень, розділених комами.
- `case default` виконується, коли жоден інший `case` не збігається.
  Без нього, якщо нічого не збігається, нічого не виконується.
- На відміну від `switch` у C і JavaScript та традиційного `switch` у Java, один блок ніколи не переходить у наступний, тому тут немає `break`.
- Жодне значення не може траплятися більше ніж в одному `case`: компілятор повідомляє про помилку.

### Діапазони

`case` може збігатися з діапазоном значень, записаним через двокрапку, включно з обома кінцями.
Будь-який кінець можна не вказувати:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### Рядки тексту

Селектор має бути `integer`, `character` або `logical`, а не числом з плаваючою комою.
Селектор-рядок тексту порівнюється з кожним значенням так само, як це робить `==`, з концепції [Рядки тексту][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Значення в кожному `case` мають бути константами, наприклад літералами: змінна не допускається.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
