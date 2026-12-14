# 關於

程序可以接受另一個程序作為引數，並呼叫它。
這讓同一個程序能以多種方式完成工作：對陣列的每個元素套用任意函式、計算通過任意測試的元素數量，或求出任意曲線下的面積。

Python、JavaScript 和 Julia 等語言會把函式視為值，這些值可以存放在變數中、由其他函式回傳，也可以直接寫成匿名函式或 lambda。
Fortran 的限制比較多：

- 程序可以作為引數傳遞，這就是本概念涵蓋的內容；
- 沒有匿名函式或 lambda，因此每個要傳遞的程序都必須以一般方式撰寫並命名；
- 程序不能回傳另一個程序，而最接近「可存放程序的變數」的東西是*程序指標*，本課程大綱不涵蓋這個主題。

這使得 Fortran 的程序引數更接近 C 的函式指標，而不是 Python 的函式。

## 傳遞程序

這裡有一個函式，會把另一個函式`f`套用到陣列的每個元素，就像 Python 和 JavaScript 中的`map`那樣：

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

引數`f`是以`interface`區塊宣告的。
這個區塊重複函式的第一行與各項宣告，但不包含函式主體：它說明了`f`必須是哪一種函式，這裡是一個接受`integer`並回傳`integer`的函式。
在`apply_to_all`中，`f`會像其他函式一樣被呼叫。

呼叫端傳遞函式名稱，不加括號或引數：

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

編譯器會檢查傳入的函式是否符合介面：它的引數、這些引數的型別與 intent 屬性，以及結果的型別。
不相符時會產生編譯錯誤，例如`Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`。

副程式也可以用同樣的方式傳遞，只要在介面區塊中使用`subroutine`即可。

## 抽象介面

如果每個程序引數都要把介面區塊完整寫出來，很快就會顯得重複。
在模組中、`contains`之前宣告一次*抽象介面*，就能為介面命名：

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

名稱`int_function`和`int_test`是介面的名稱，不是實際函式的名稱。
接著用`procedure`宣告來宣告具有該介面的引數：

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

`procedure(int_test) :: test`等同於為`test`撰寫介面區塊，但更簡短，而且每個接受測試的程序都可以共用它。

## 範例：數值積分

程序引數是科學程式碼中古老而常見的模式，因為這類程式碼經常需要能適用於任意函式的計算。
梯形法則會把細長梯形的面積加總起來，藉此近似求出曲線下的面積：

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

## 選用的程序引數

程序引數可以是`optional`，就像[選用引數概念][concept-optional-arguments]中所述，而`present`可以判斷是否提供了該引數：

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

## 純程序引數

來自[逐元素程序概念][concept-elemental-procedures]的純程序只能呼叫純程序，這也包括它的程序引數。
因此介面必須標明`pure`：

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

若純程序中有引數宣告為`procedure(int_function)`，會造成編譯錯誤：`Dummy procedure 'f' of PURE procedure at (1) must also be PURE`。
而當介面標明`pure`時，傳遞不是純程序的函式會造成介面不相符。

## 可以傳遞的內容

- 模組中的任何程序，不論是函式或副程式，只要符合介面即可。
- 你自行撰寫的逐元素程序無法傳遞：這會造成編譯錯誤，`ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`。
  請改為傳遞一個不是逐元素的函式，或一個純函式。
- 只有部分內建函式可以傳遞，而且必須先在呼叫端程序中宣告`intrinsic`，例如`intrinsic :: dsqrt`。
  傳遞的名稱必須是針對單一型別的*特定*名稱：`sqrt`傳遞的是預設`real`的平方根，因此`double precision`要用`dsqrt`，而`integer`的絕對值要用`iabs`。
  許多內建函式（例如`max`和`min`）完全無法傳遞：`Intrinsic 'max' at (1) is not allowed as an actual argument`。
  通常比較簡單的做法，是用自己寫的函式包住內建函式，再傳遞那個函式。

### 內部程序

一個程序可以在自身的`contains`敘述與`end`敘述之間，包含屬於自己的程序。
這些*內部程序*可以使用包含它們的程序中的變數，而且從 Fortran 2008 起，它們可以作為引數傳遞：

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

`times_factor`使用了`factor`，也就是`scaled_sum`的引數，這已經是 Fortran 最接近閉包的做法了。
但 GFortran 會在堆疊上以一小段程式碼建立這類呼叫，連結器會警告程式`requires executable stack`。
有些系統會拒絕執行這類程式，因此把內部程序當作引數時要小心。

## 延伸閱讀

- [Fortran-lang：程序][ref-fortran-organising-code]
- [Intel Fortran：抽象介面][web-intel-abstract-interface]
- [Intel Fortran：`PROCEDURE`宣告][web-intel-procedure]
- [維基百科：高階函式][wiki-higher-order-function]
- [維基百科：梯形法則][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
