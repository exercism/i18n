# مقدمه

## دستور `select case`

### ساختار `select case`

وقتی لازم است یک مقدار با چندین ثابت مقایسه شود، ساختار `select case` اغلب از زنجیره‌ای از بلوک‌های `else if` خواناتر است؛ این ساختار را در [مفهوم شرط‌ها][concept-conditionals] می‌بینید:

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

مقداری که بعد از `select case` می‌آید *انتخاب‌گر* است.
Fortran بلوکِ `case` را که مقدارهایش با آن مطابقت دارند اجرا می‌کند و سپس بعد از `end select` ادامه می‌دهد.

- یک `case` می‌تواند چندین مقدار را فهرست کند که با ویرگول از هم جدا می‌شوند.
- `case default` زمانی اجرا می‌شود که هیچ `case` دیگری مطابقت نداشته باشد.
  بدون آن، اگر هیچ مقداری مطابقت نداشته باشد، هیچ بلوکی اجرا نمی‌شود.
- برخلاف `switch` در C و JavaScript و `switch` سنتی در Java، هیچ بلوکی به بلوک بعدی راه پیدا نمی‌کند، پس `break` وجود ندارد.
- هیچ مقداری نمی‌تواند در بیش از یک `case` بیاید: کامپایلر خطا گزارش می‌دهد.

### بازه‌ها

یک `case` می‌تواند با یک بازه از مقدارها مطابقت کند که با دو نقطه نوشته می‌شود و هر دو سر آن شامل می‌شوند.
می‌توان هر یک از دو سر را حذف کرد:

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

### رشته‌ها

انتخاب‌گر باید از نوع `integer`، `character` یا `logical` باشد، نه یک عدد ممیز شناور.
انتخاب‌گر رشته‌ای با هر مقدار همان‌گونه مقایسه می‌شود که `==` آن را مقایسه می‌کند؛ در [مفهوم رشته‌ها][concept-strings] به این موضوع پرداخته شده است:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

مقدارهای هر `case` باید ثابت باشند، مانند مقادیر لیترال: متغیر مجاز نیست.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
