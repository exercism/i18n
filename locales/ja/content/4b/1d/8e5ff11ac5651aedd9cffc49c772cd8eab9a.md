# 概要

手続きは、別の手続きを引数として受け取り、それを呼び出すことができます。これにより、1つの手続きでさまざまな処理をこなせます。配列のすべての要素に任意の関数を適用したり、任意のテストを満たす要素を数えたり、任意の曲線の下の面積を求めたりできるのです。

PythonやJavaScript、Juliaなどの言語では、関数を値として扱います。関数を変数に代入したり、他の関数から返したり、その場で無名関数やラムダとして書いたりできます。Fortranには次のような制限があります。

- 手続きを引数として渡すことはできます。この概念ではその方法を扱います。
- 無名関数やラムダはありません。そのため、渡す手続きはすべて通常の方法で書き、名前を付ける必要があります。
- 手続きが別の手続きを返すことはできません。手続きを保持する変数に最も近いのは*手続きポインター*ですが、このシラバスでは扱いません。

そのため、Fortranの手続き引数は、Pythonの関数というよりもCの関数ポインターに近いものです。

## 手続きを渡す

次は、別の関数`f`を配列のすべての要素に適用する関数です。PythonやJavaScriptの`map`と似た働きをします。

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

引数`f`は`interface`ブロックで宣言します。このブロックには、関数の本体を除いた最初の行と宣言を繰り返し書きます。つまり、`f`がどのような種類の関数でなければならないかを示します。ここでは、`integer`を受け取って`integer`を返す関数です。`apply_to_all`の中では、`f`は他の関数と同じように呼び出せます。

呼び出す側は、括弧や引数を付けずに関数名を渡します。

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

コンパイラーは、渡された関数がインターフェースと一致するかどうかを確認します。具体的には、引数、その型とintent属性、そして結果の型です。一致しない場合はコンパイルエラーになります。たとえば、`Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`のようなエラーです。

サブルーチンも同じように渡せます。インターフェースブロックに`subroutine`を書きます。

## 抽象インターフェース

手続き引数ごとにインターフェースブロックを書くのは、すぐに同じような記述を繰り返すことになります。*抽象インターフェース*をモジュールの`contains`より前に一度宣言しておくと、インターフェースに名前を付けられます。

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

`int_function`と`int_test`という名前は、実際の関数名ではなくインターフェースの名前です。次に、`procedure`宣言でそのインターフェースを持つ引数を宣言します。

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

`procedure(int_test) :: test`は、`test`のインターフェースブロックと同じ意味ですが、より短く書けます。テストを受け取る手続きは、どれもこれを共有できます。

## 例：数値積分

手続き引数は、科学技術計算のコードで古くからよく使われるパターンです。任意の関数に使える計算が必要になることがよくあります。台形公式は、細い台形の面積を足し合わせることで、曲線の下の面積を近似的に求めます。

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

## 省略可能な手続き引数

手続き引数は、[省略可能な引数の概念][concept-optional-arguments]のように`optional`にできます。また、`present`を使うと、その引数が渡されたかどうかを確認できます。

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

## 純粋な手続き引数

[要素別手続きの概念][concept-elemental-procedures]で扱う純粋な手続きは、純粋な手続きだけを呼び出せます。手続き引数も例外ではありません。そのため、インターフェースには`pure`と書く必要があります。

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

`procedure(int_function)`で宣言された引数を持つ純粋な手続きは、コンパイルエラーになります。エラーは`Dummy procedure 'f' of PURE procedure at (1) must also be PURE`です。また、インターフェースに`pure`と書かれているのに純粋でない関数を渡すと、インターフェースの不一致になります。

## 渡せるもの

- モジュール内の手続きは、関数でもサブルーチンでも、インターフェースに一致すれば渡せます。
- 自分で書いた要素別手続きは渡せません。コンパイルエラーになります。エラーは`ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`です。代わりに、要素別でない関数か純粋な関数を書いて渡してください。
- 組み込み関数は一部だけ渡せます。しかも、呼び出し側の手続きで`intrinsic :: dsqrt`のような`intrinsic`宣言をしたあとに限ります。渡す名前は、1つの型に対応する*特定の*名前にする必要があります。`sqrt`は既定の`real`の平方根を渡すので、`double precision`なら`dsqrt`、`integer`の絶対値なら`iabs`です。`max`や`min`など多くの組み込み関数は、そもそも渡せません。エラーは`Intrinsic 'max' at (1) is not allowed as an actual argument`です。組み込み関数を自作の関数で包んでから渡すほうが、たいていは簡単です。

### 内部手続き

手続きは、`contains`文とその手続き自身の`end`文の間に、独自の手続きを含めることができます。こうした*内部手続き*は、それを含む手続きの変数を使えます。Fortran 2008以降では、引数として渡すこともできます。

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

`times_factor`は`scaled_sum`の引数である`factor`を使います。これは、Fortranでクロージャーに最も近いものです。ただし、GFortranはこのような呼び出しをスタック上の小さなコードで組み立てます。そのため、リンカーは、プログラムが`requires executable stack`だと警告します。このようなプログラムの実行を拒否するシステムもあるので、内部手続きを引数として使うときは慎重にしてください。

## 参考資料

- [Fortran-lang: 手続き][ref-fortran-organising-code]
- [Intel Fortran: 抽象インターフェース][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE`宣言][web-intel-procedure]
- [Wikipedia: 高階関数][wiki-higher-order-function]
- [Wikipedia: 台形公式][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
