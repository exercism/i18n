# 简介

Fortran 是第一种被广泛使用的高级编程语言。它最早出现在 1957 年，至今仍在继续开发并被广泛使用，尤其是在科学计算领域。

本课程使用该语言的一种现代形式，即 Fortran 2008 标准。你的代码会使用 GNU Fortran 编译器 GFortran 来编译和测试。

## 模块

在本课程中，每个提交的解答都是一个*模块*，也就是一个存放常量和函数的有名字的容器。测试放在一个单独的程序里，这个程序会使用你的模块。

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none`会让编译器在你忘记声明某个名称时报错。一定要写上它。
- `contains`把声明和函数分隔开。
- `!`用于开始注释，注释会一直延伸到行尾。在本教学大纲中，代码示例里的`! =>`表示表达式的值。

练习文件里已经为你写好了这个基本结构。

## 声明

Fortran 是静态类型语言：每个变量都有一个固定的类型，你在使用变量之前要先声明它。这个概念只使用一种类型`integer`来表示整数。

```fortran
integer :: width
```

`parameter`属性用于声明常量。必须给它一个值，而且这个值永远不能改变：

```fortran
integer, parameter :: sides = 4
```

## 算术

`+`、`-`和`*`分别用于加、减和乘，括号会按你预期的方式分组。

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## 函数

下面是一个包含一个常量和两个函数的模块。第一个函数求正方形的周长，第二个函数求一个外框的周长，这个外框位于正方形外侧，每边都留有一个间隙：

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

调用这些函数会得到下面这些结果：

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- 第一行给出结果类型，接着是函数名和它的实参。
- 所有声明都要放在最前面，位于其他任何语句之前。
- 每个实参也都必须声明。`intent(in)`表示函数只读取它。
- 函数可以声明自己的变量，比如`outer_length`，用来保存过程中需要的值。
- 要设置结果，就给函数自己的名字赋值。不能像在 Python、Java 或 JavaScript 中那样，写成带值的`return`。
- 函数可以使用模块中的常量，也可以按任意顺序相互调用。

按照约定，名称是用下划线分隔的小写单词，例如`frame_length`。
