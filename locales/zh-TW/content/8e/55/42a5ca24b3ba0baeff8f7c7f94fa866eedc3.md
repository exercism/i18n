# 簡介

線性代數是研究向量與矩陣的數學，而 Fortran 內建了函式，可以處理其中最常見的運算。

## 向量

向量，例如平面上的一個點或一個方向，是一維的陣列，元素的型別通常是 `double precision`。
把向量相加，或把向量乘上一個數字，都是逐元素進行的，就像[陣列運算][concept-array-operations]概念裡說的一樣：

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` 與 `norm2`

`dot_product` 會把兩個大小相同的向量逐元素相乘，再把結果加總：

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

兩個長度為 1 的向量，當它們指向同一方向時，內積為 1；夾角為直角時為 0；指向相反方向時則為 -1。

`norm2` 會給出向量的長度，也就是各元素平方和的平方根。
把向量除以它的長度，會得到一個長度為 1、方向相同的向量，這稱為將向量*正規化*：

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

和 `sum` 一樣，`norm2` 也接受 `dim` 引數，所以 `norm2(m, dim=1)` 會給出矩陣 `m` 每一欄的長度。

## 矩陣乘法：`matmul`

`a * b` 會把兩個矩陣逐元素相乘，這並不是矩陣乘積。
`matmul(a, b)` 才是：結果的每個元素，都是 `a` 的某一列與 `b` 的某一欄的內積。
因此 `a` 的欄數必須等於 `b` 的列數，而結果的列數與 `a` 相同、欄數與 `b` 相同：

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

行末的 `&` 會讓敘述延續到下一行。

`matmul` 也能把矩陣乘上一個向量，並將它視為一欄：

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## 旋轉

乘上一個*旋轉矩陣*，會讓平面上的向量繞著原點轉動。
這個矩陣會讓向量以逆時針方向旋轉 θ 角：

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` 和 `cos` 接受的是以*弧度*為單位的角度：轉一整圈是 2π 弧度，而直角是 π/2。
Fortran 沒有表示 π 的常數，但反餘弦函式 `acos` 可以算出它，因為餘弦值為 -1 的角度正是 π。
`parameter` 常數可以用這類內建函式計算出來：

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## 比較結果

如同[數字][concept-numbers]概念所說，用 `double precision` 計算出來的結果很少是精確的，`cos(pi / 2)` 就是個好例子。
所以要用容差來比較，而不是直接用 `==` 喔：

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
