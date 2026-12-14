# 简介

派生类型（见[派生类型概念][concept-derived-types]）除了数据，还可以包含过程。属于某个类型的过程叫做*类型绑定过程*，它很像 Python、Java 或 C++ 中的方法。

## 把过程绑定到类型

在类型定义中，类型会在 `contains` 行之后列出它的各个过程。过程本身则照常写在模块自己的 `contains` 之后：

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

每条 `procedure` 行都是一个*绑定*。`procedure :: increment`把子程序 `increment` 以它自己的名字绑定。`procedure :: total => counter_total`把函数 `counter_total` 绑定到名字 `total` 上。

## 传入对象：`class`

每个绑定过程的第一个实参，就是调用该过程时所作用的值，即*传入对象*。它用 `class(counter)` 声明，而不是 `type(counter)`：用 `type` 会导致编译错误。`class` 也接受在 `counter` 之上构建的类型，本概念不涉及这部分；目前请始终用 `class` 声明传入对象。

名字 `self` 只是一种约定，和 Python 一样；Java 和 C++ 里的 `this` 也很常见。会修改对象的子程序把它声明为 `intent(inout)`，只读取对象的则声明为 `intent(in)`。

## 调用类型绑定过程

类型绑定过程用 `%` 调用，和组件一样。传入对象不在实参列表中：它就是 `%` 前面的那个值。

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

函数必须带括号，即使没有参数：`c%total`会导致编译错误。

其他实参照常写在括号里。如果为下面这个子程序添加绑定 `procedure :: add`：

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)`会给`c%count`加上 5。

实参也可以是同类型的另一个值，用 `class(counter)` 或 `type(counter)` 声明：

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

添加绑定 `procedure :: same_count` 之后，`a%same_count(b)`会比较 `a` 和 `b`。

## 私有组件

声明为 `private` 的组件只能在该类型所属模块的代码中使用：

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

在模块之外，`c%count`现在会导致编译错误，因此改变计数值的唯一途径是 `increment` 和 `add`，读取它的唯一途径是 `total`。这样，模块中的过程就能决定计数值可以怎样变化：例如，`add` 可以忽略负数。

在模块之外，不能通过结构构造函数为私有组件提供值。所以模块通常会提供一个函数来构造新值。它是普通的模块函数，而不是绑定，因为此时还没有可供调用的值：

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
