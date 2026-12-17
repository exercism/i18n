# 简介

## 条件判断

### 比较运算符

Fortran 有六个比较运算符，用于比较两个数字并给出一个`logical`结果，相关内容见[布尔概念][concept-booleans]：

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

“不等于”写作`/=`，而不是许多其他语言里的`!=`：在 Fortran 中，注释以`!`开头。

当一次比较中混用`integer`和`double precision`时，整数会先被转换，这一点与[数字概念][concept-numbers]中算术运算的规则相同。

`double precision`的计算结果很少是精确的，所以不要用`==`来比较它们。应当检查它们的差是否小于一个很小的数，这个数称为*容差*，比如`1.0d-9`，也就是 0.000000001：

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

比较在算术运算之后、逻辑运算符（例如`.and.`和`.or.`）之前进行，因此下面这些都不需要加括号：

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

比较不能链式书写：`1 <= n <= 5`会报编译错误，如果写在`if`里，错误信息只有`Syntax error in IF-expression`。
请改成`1 <= n .and. n <= 5`。

### `if` 结构

`if`结构只在条件为真时运行一段语句块。
条件总是写在括号里，后面紧跟`then`。
条件必须是`logical`类型：如果`n`是`integer`，那么`if (n)`会报编译错误。

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if`块用来测试更多条件，而`else`块在所有这些条件都不为真时运行。
Fortran 从上到下依次测试条件，只运行第一个为真的条件所对应的块。

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

在函数中，要确保每条执行路径都设置了结果。
否则，函数可能返回一个毫无意义的值。

### `if` 语句

如果只有一条语句，可以写成单行形式，不需要`then`和`end if`：

```fortran
if (n < 0) n = 0
```

这种形式不能带`else`。

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
