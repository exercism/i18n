# はじめに

線形代数はベクトルと行列を扱う数学です。Fortranには、その中でもよく使う演算のための組み込み関数が用意されています。

## ベクトル

ベクトルとは、平面上の点や向きのようなものを表す1次元の配列で、多くの場合 `double precision` を使います。
ベクトル同士の足し算や、ベクトルを数値倍する計算は、[配列の演算のコンセプト][concept-array-operations]で説明したとおり、要素ごとに行われます。

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product`と`norm2`

`dot_product`は、同じサイズの2つのベクトルの要素同士を掛けて、その結果を合計します。

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

長さ1の2つのベクトルの内積は、同じ向きなら1、直角なら0、逆向きなら-1になります。

`norm2`はベクトルの長さを返します。各要素を2乗した和の平方根です。
ベクトルをその長さで割ると、同じ向きで長さ1のベクトルが得られます。これをベクトルの*正規化*といいます。

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

`sum`と同様、`norm2`は`dim`引数を受け取ります。そのため`norm2(m, dim=1)`は、行列`m`の各列の長さを返します。

## 行列の積：`matmul`

`a * b`は2つの行列の要素同士を掛けるだけで、行列の積ではありません。
`matmul(a, b)`は行列の積を計算します。結果の各要素は、`a`の行と`b`の列の内積です。
したがって、`a`の列数と`b`の行数は等しくなければなりません。結果の行列は、`a`の行数と`b`の列数を持ちます。

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

行末の`&`は、文が次の行に続くことを表します。

`matmul`は行列とベクトルの積も計算できます。このときベクトルは列として扱われます。

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## 回転

*回転行列*を掛けると、平面上のベクトルを原点を中心に回転させることができます。
次の行列は、角度θだけ反時計回りに回転させます。

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin`と`cos`は角度を*ラジアン*で受け取ります。1周は2πラジアン、直角はπ/2です。
Fortranにはπの定数がありませんが、逆余弦を計算する`acos`を使えば得られます。コサインが-1になる角度がπだからです。
`parameter`定数は、こうした組み込み関数で計算できます。

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## 計算結果の比較

[数値のコンセプト][concept-numbers]で説明したとおり、`double precision`を使った計算の結果はめったに正確になりません。`cos(pi / 2)`の結果がそのよい例です。
そのため、`==`で比較するのではなく、許容差を設けて比較します。

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
