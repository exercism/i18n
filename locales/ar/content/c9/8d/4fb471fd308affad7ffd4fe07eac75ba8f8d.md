# مقدمة

## اختيار الحالة

### بنية `select case`

عندما يجب مقارنة قيمة واحدة بعدة ثوابت، تكون بنية `select case` غالبًا أوضح من تسلسل كتل `else if`، من [مفهوم الشروط][concept-conditionals]:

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

القيمة بعد `select case` هي *المُحدِّد*.
يشغّل Fortran كتلة `case` التي تطابق قيمُها المُحدِّد، ثم يتابع بعد `end select`.

- يمكن أن يسرد `case` عدة قيم مفصولة بفواصل.
- تُنفَّذ `case default` عندما لا يطابق أي `case` آخر.
  وبدونها، إذا لم يطابق شيء، فلا يُنفَّذ شيء.
- على عكس `switch` في C وJavaScript، و`switch` التقليدي في Java، لا تستمر الكتلة إلى الكتلة التالية أبدًا، لذا لا وجود لـ `break`.
- لا يجوز أن تظهر أي قيمة في أكثر من `case` واحد: يُبلّغ المترجم عن خطأ.

### النطاقات

يمكن أن يطابق `case` نطاقًا من القيم، يُكتب بنقطتين، مع تضمين الطرفين.
يمكن حذف أي من الطرفين:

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

### السلاسل النصية

يجب أن يكون المُحدِّد من النوع `integer` أو `character` أو `logical`، لا عددًا ذا فاصلة عائمة.
إذا كان المُحدِّد سلسلةً نصية، فسيُقارَن بكل قيمة كما يقارنها `==`، من [مفهوم السلاسل النصية][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

يجب أن تكون القيم في كل `case` ثوابت، مثل القيم الحرفية: لا يُسمح بالمتغيرات.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
