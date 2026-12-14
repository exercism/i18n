# 关于

过程可以把另一个过程作为实参，并调用它。
这样一个过程就能以多种方式完成工作：把任意函数应用到数组的每个元素上，统计通过任意测试的元素个数，或者求出任意曲线下的面积。

Python、JavaScript 和 Julia 等语言把函数当作值，这些值可以存入变量、从其他函数返回，也可以在需要时现场写成匿名函数或 lambda。
Fortran 则更受限：

- 过程可以作为实参传递，本概念讲的就是这一点；
- 没有匿名函数或 lambda，因此每个被传递的过程都必须按常规方式编写并命名；
- 过程不能返回另一个过程；最接近“存放过程的变量”的东西是*过程指针*，本教学大纲不涉及它。

因此，Fortran 的过程实参更接近 C 中的函数指针，而不是 Python 的函数。

## 传递过程

下面这个函数把另一个函数`f`应用到数组的每个元素上，很像 Python 和 JavaScript 中的`map`：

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

实参`f`通过一个`interface`块声明。
这个块重复函数的首行和声明，但不包含函数体：它说明`f`必须是什么类型的函数；在这里，是一个接收`integer`并返回`integer`的函数。
在`apply_to_all`内部，`f`像其他函数一样被调用。

调用方传入函数名，不加括号或实参：

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

编译器会检查传入的函数是否与接口匹配：包括它的实参、实参的类型和 intent 属性，以及返回结果的类型。
不匹配会导致编译错误，例如`Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`。

子程序也可以用同样的方式传递，只需在接口块中写一个`subroutine`。

## 抽象接口

为每个过程实参都写出接口块，很快就会变得重复。
在模块中、`contains`之前声明一次*抽象接口*，就能给接口起一个名字：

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

`int_function`和`int_test`这些名字是接口的名字，不是真实函数的名字。
然后，用`procedure`声明来声明一个具有该接口的实参：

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

`procedure(int_test) :: test`的含义与为`test`写一个接口块相同，但更简短，而且每个接收测试的过程都可以共用它。

## 示例：数值积分

过程实参是科学计算代码中一种古老而常见的模式，这类代码经常需要一种能对任意函数生效的计算。
梯形法则通过累加细长梯形的面积，来近似求出曲线下的面积：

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

## 可选过程实参

过程实参可以是`optional`，就像[可选实参概念][concept-optional-arguments]中那样；`present`可以判断它是否被传入：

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

## 纯过程实参

纯过程（见[逐元过程概念][concept-elemental-procedures]）只能调用纯过程，它的过程实参也包括在内。
因此接口必须写明`pure`：

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

如果纯过程的一个实参声明为`procedure(int_function)`，就会产生编译错误：`Dummy procedure 'f' of PURE procedure at (1) must also be PURE`。
而在接口写明`pure`的地方传入一个非纯函数，则属于接口不匹配。

## 可以传递什么

- 模块中的任何过程，无论是函数还是子程序，只要与接口匹配即可。
- 你自己编写的逐元过程不能传递：这会导致编译错误`ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`。
  请改为编写一个非逐元函数，或一个纯函数，再传递它。
- 只有部分内置函数可以传递，而且必须先有`intrinsic`声明，例如在调用过程中写`intrinsic :: dsqrt`。
  传入的名字必须是针对某一类型的*特定*名称：`sqrt`传递的是默认`real`的平方根，所以对`double precision`要用`dsqrt`，对`integer`的绝对值要用`iabs`。
  许多内置函数，例如`max`和`min`，完全不能传递：`Intrinsic 'max' at (1) is not allowed as an actual argument`。
  通常更简单的做法是把内置函数包装进你自己的函数，再传递那个函数。

### 内部过程

过程可以在`contains`语句和它自己的`end`语句之间包含自己的过程。
这些*内部过程*可以使用包含它们的过程中的变量，并且从 Fortran 2008 起，它们可以作为实参传递：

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

`times_factor`使用了`scaled_sum`的实参`factor`，这已经是最接近 Fortran 中闭包的做法了。
但 GFortran 会在栈上生成一小段代码来实现这类调用，链接器会警告程序`requires executable stack`。
有些系统会拒绝运行这类程序，因此把内部过程作为实参时要小心。

## 延伸阅读

- [Fortran-lang：过程][ref-fortran-organising-code]
- [Intel Fortran：抽象接口][web-intel-abstract-interface]
- [Intel Fortran：`PROCEDURE` 声明][web-intel-procedure]
- [Wikipedia：高阶函数][wiki-higher-order-function]
- [Wikipedia：梯形法则][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
