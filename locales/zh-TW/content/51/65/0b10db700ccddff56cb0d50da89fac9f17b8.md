# 簡介

## 條件判斷

### 比較運算子

Fortran 有六個比較運算子，用來比較兩個數字，並產生一個`logical`結果，來自[布林值概念][concept-booleans]：

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

「不等於」是`/=`，不是許多其他語言裡的`!=`：在 Fortran 中，`!` 代表註解的開始。

當比較運算中混用`integer`和`double precision`時，`integer`會先被轉換，就像[數字概念][concept-numbers]中的算術運算一樣。

`double precision`運算的結果很少是精確的，所以不要用`==`比較它們。改成檢查兩者的差值是否小於一個很小的數字，稱為*容差*，例如`1.0d-9`，也就是 0.000000001：

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

比較運算會在算術運算之後、邏輯運算子（例如`.and.`和`.or.`）之前套用，所以下面這些都不需要括號：

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

比較不能串接：`1 <= n <= 5`會造成編譯錯誤，在`if`中只會顯示`Syntax error in IF-expression`。請改寫成`1 <= n .and. n <= 5`。

### `if` 結構

`if`結構只有在條件為真時，才會執行一個敘述區塊。條件一定要放在括號中，後面接著`then`。它必須是`logical`：如果`n`是`integer`，那麼`if (n)`會造成編譯錯誤。

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if`區塊會測試後續的條件，而`else`區塊會在這些條件都不成立時執行。Fortran 會由上而下逐一測試條件，只執行第一個成立條件的區塊。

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

在函式中，請確保每一條執行路徑都會設定結果。否則，函式可能回傳一個沒有意義的值。

### `if` 敘述

如果只有一個敘述，可以使用單行形式，不需要`then`或`end if`：

```fortran
if (n < 0) n = 0
```

這種形式不能有`else`。

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
