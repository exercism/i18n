# 简介

线性代数是研究向量和矩阵的数学，Fortran 为它最常见的运算提供了内置函数。

## 向量

向量，比如平面上的一个点或一个方向，是一维数组，通常是`double precision`类型的。
向量的加法，或者把向量乘以一个数，都是逐元素进行的，就像[数组操作概念][concept-array-operations]里那样：

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` 和 `norm2`

`dot_product`把两个大小相同的向量逐元素相乘，再把结果加起来：

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

两个长度为 1 的向量的点积，在它们方向相同时是 1，成直角时是 0，方向相反时是 -1。

`norm2`给出向量的长度，也就是各元素平方和的平方根。
把向量除以它的长度，就得到一个方向相同、长度为 1 的向量，这叫作对向量*归一化*：

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

和`sum`一样，`norm2`也接受一个`dim`实参，所以`norm2(m, dim=1)`给出矩阵`m`每一列的长度。

## 矩阵乘法：`matmul`

`a * b`把两个矩阵逐元素相乘，这并不是矩阵乘积。
`matmul(a, b)`才是：结果的每个元素，是`a`的一行与`b`的一列的点积。
所以`a`的列数必须等于`b`的行数，结果的行数取自`a`，列数取自`b`：

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

行末的`&`表示语句在下一行继续。

`matmul`也能把矩阵与向量相乘，这时它把向量当作一列：

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## 旋转

乘以一个*旋转矩阵*，会把平面上的向量绕原点转过去。
下面这个矩阵把它们逆时针旋转角度 θ：

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin`和`cos`接受的角以*弧度*为单位：转一整圈是 2π 弧度，直角是 π/2。
Fortran 没有表示 π 的常量，但反余弦函数`acos`能算出它，因为余弦为 -1 的那个角就是 π。
`parameter`常量可以用这样的内置函数算出来：

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## 比较结果

正如[数字概念][concept-numbers]中所说，`double precision`的计算结果很少是精确的，`cos(pi / 2)`就是一例。
所以比较它们时要用容差，而不是用`==`：

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
