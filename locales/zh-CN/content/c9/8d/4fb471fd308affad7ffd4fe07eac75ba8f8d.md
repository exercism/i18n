# 介绍

## Select Case

### `select case` 结构

当一个值必须与多个常量比较时，`select case` 结构通常比一串 `else if` 块更清晰（参见[条件判断概念][concept-conditionals]）：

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

`select case`后面的值称为*选择器*。
Fortran 会运行取值与之匹配的那个`case`分支，然后跳到`end select`之后继续执行。

- 一个`case`可以列出多个值，用逗号分隔。
- 当没有其他`case`匹配时，运行`case default`。
  如果没有它，而又没有任何`case`匹配，那就什么都不运行。
- 与 C 和 JavaScript 的`switch`以及 Java 传统的`switch`不同，一个分支运行完不会接着进入下一个分支，因此没有`break`。
- 同一个值不能出现在多个`case`中：编译器会报错。

### 范围

`case`可以匹配一段范围，用冒号表示，两端都包含在内。
任意一端都可以省略：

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

### 字符串

选择器必须是`integer`、`character`或`logical`，不能是浮点数。
字符串选择器会像`==`一样与每个值逐一比较（参见[字符串概念][concept-strings]）：

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

每个`case`中的值都必须是常量，例如字面量：不能使用变量。

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
