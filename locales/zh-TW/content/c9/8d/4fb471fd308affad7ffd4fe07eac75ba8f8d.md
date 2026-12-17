# 簡介

## Select Case

### `select case`建構

當一個值要和好幾個常數比較時，`select case`建構通常比一連串`else if`區塊更清楚。這一點在[條件判斷概念][concept-conditionals]中提過：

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

`select case`後面的值稱為*選擇器*。
Fortran 會執行數值與它相符的那個`case`區塊，然後從`end select`之後繼續往下走。

- 一個`case`可以列出好幾個值，用逗號分隔。
- 沒有其他`case`符合時，就會執行`case default`。
  如果沒有它，又沒有任何值相符，就什麼都不會執行。
- 和 C、JavaScript 的`switch`以及 Java 傳統的`switch`不同，一個區塊執行完不會接著跑進下一個，所以不需要`break`。
- 同一個值不能出現在一個以上的`case`裡：編譯器會回報錯誤。

### 範圍

`case`也可以比對一段範圍的值，用冒號表示，兩端都包含在內。
任一端都可以省略：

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

### 字串

選擇器必須是`integer`、`character`或`logical`，不能是浮點數。
字串選擇器與每個值的比較方式，就跟`==`的比較一樣，這在[字串概念][concept-strings]中提過：

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

每個`case`中的值都必須是常數，例如字面值：不能使用變數。

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
