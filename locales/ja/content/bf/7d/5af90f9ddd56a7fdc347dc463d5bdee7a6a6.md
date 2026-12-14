# はじめに

[派生型のコンセプト][concept-derived-types]で扱う派生型は、データだけでなく手続きも持つことができます。型に属する手続きのことを*型束縛手続き*と呼びます。PythonやJava、C++のメソッドによく似たものです。

## 手続きを型に束縛する

型は、型定義の中にある`contains`行のあとに、自分の手続きを並べます。手続きそのものは、これまでどおり、モジュール自身の`contains`のあとに書きます。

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

`procedure`の行はそれぞれ*束縛*です。`procedure :: increment`は、サブルーチン`increment`をそのままの名前で束縛します。`procedure :: total => counter_total`は、関数`counter_total`を`total`という名前で束縛します。

## 渡されるオブジェクト：`class`

束縛された手続きの最初の引数は、その手続きを呼び出す対象となる値で、*渡されるオブジェクト*と呼びます。宣言には`type(counter)`ではなく`class(counter)`を使います。`type`を使うとコンパイルエラーになります。`class`は`counter`を土台に作った型も受け付けますが、それはこのコンセプトでは扱いません。今のところは、渡されるオブジェクトには必ず`class`を使ってください。

`self`という名前はあくまで慣習で、Pythonと同じです。JavaやC++のように`this`とするのもよくある書き方です。オブジェクトを変更するサブルーチンでは`intent(inout)`を、読むだけのサブルーチンでは`intent(in)`を宣言します。

## 型束縛手続きを呼び出す

型束縛手続きは、構成要素と同じように`%`を使って呼び出します。渡されるオブジェクトは引数リストには含まれません。`%`の前にある値がそれです。

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

関数は、引数がなくても括弧（`()`）が必要です。`c%total`と書くとコンパイルエラーになります。

ほかの引数は、いつもどおり括弧の中に続けて書きます。次のサブルーチンに`procedure :: add`という束縛を付けるとします。

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)`は`c%count`に5を足します。

引数には、同じ型の別の値を渡すこともできます。その場合は`class(counter)`または`type(counter)`で宣言します。

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

`procedure :: same_count`という束縛を付ければ、`a%same_count(b)`で`a`と`b`を比べられます。

## 非公開の構成要素

`private`を付けて宣言した構成要素は、その型があるモジュールの中のコードからしか使えません。

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

モジュールの外で`c%count`と書くとコンパイルエラーになるので、カウントを変更するには`increment`と`add`を使うしかなく、読み取るには`total`を使うしかありません。こうすると、カウントをどう変えてよいかをモジュールの手続き側で決められます。たとえば`add`は、負の数を無視するようにもできます。

モジュールの外では、構造体コンストラクターで非公開の構成要素に値を与えることはできません。そのため、モジュールは新しい値を作る関数を用意するのがふつうです。まだ呼び出す対象の値がないので、これは束縛ではなく、ふつうのモジュール関数です。

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
