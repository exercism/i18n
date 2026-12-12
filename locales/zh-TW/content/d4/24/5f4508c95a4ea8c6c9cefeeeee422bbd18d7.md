# 簡介

Fortran 是第一個被廣泛使用的高階程式語言。它最早在 1957 年問世，至今仍在持續開發，也仍被廣泛使用，尤其是在科學計算方面。

本課程採用的是這門語言的現代版本，也就是 Fortran 2008 標準。你的程式碼會用 GNU Fortran 編譯器 GFortran 來編譯與測試。

## 模組

在本課程中，每一份解答都是一個*模組*，也就是一個有名字的容器，用來放常數和函式。測試則放在另一個獨立的程式裡，由它來使用你的模組。

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none`會告訴編譯器：如果你忘了宣告某個名稱，就回報錯誤。請務必每次都加上它。
- `contains`用來分隔宣告和函式。
- `!`會開始一段註解，範圍一直到該行結尾。在課程大綱裡，程式碼範例中的`! =>`代表運算式的值。

練習檔案裡已經幫你準備好這個骨架了。

## 宣告

Fortran 是靜態型別的語言：每個變數都有固定的型別，你必須在使用變數之前*宣告*它。這個概念只會用到一種型別，也就是用來表示整數的`integer`。

```fortran
integer :: width
```

`parameter`屬性用來宣告常數。它一定要給定一個值，而這個值永遠不會改變：

```fortran
integer, parameter :: sides = 4
```

## 算術

`+`、`-`和`*`分別代表加、減、乘，而括號的分組方式跟你預期的一樣。

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## 函式

下面是一個模組，裡面有一個常數和兩個函式。第一個函式算出正方形的周長，第二個函式則算出一個外框的周長；這個外框位在正方形外側，每一邊都留有一段間隙：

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

呼叫這些函式會得到以下結果：

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- 第一行先寫結果的型別，接著是函式的名稱和它的引數。
- 所有宣告都要放在最前面，排在其他敘述之前。
- 每個引數也都必須宣告。`intent(in)`表示函式只會讀取它。
- 函式可以宣告自己的變數，例如`outer_length`，用來存放過程中需要的值。
- 要設定結果，就把值指定給函式自己的名稱。你不能像在 Python、Java 或 JavaScript 裡那樣，寫`return`同時帶一個值。
- 函式可以使用模組裡的常數，彼此之間也能以任何順序互相呼叫。

依照慣例，名稱會是小寫的單字，並以底線分隔，例如`frame_length`。
