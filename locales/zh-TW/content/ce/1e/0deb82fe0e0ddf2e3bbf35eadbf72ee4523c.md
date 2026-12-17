# 介紹

## 字串

### `character` 型別

Fortran 的字串型別叫做`character`。字串常值寫在雙引號或單引號之間：

```fortran
"Hello"
'Hello'
```

每個`character`值都有一個*長度*，這是它型別的一部分。用`character(len=n)`宣告的變數，永遠剛好存放`n`個字元。較短的值會在尾端補上空白，較長的值則會被截斷：

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

如果沒有指定長度，例如`character :: initial`，長度就是 1。

常數可以用`len=*`從本身的值取得長度：

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

在本課程大綱中，字串結果會用雙引號表示，這樣就能看出兩端的空白。

### 字串作為引數與結果

接受字串的函式會用`len=*`宣告它，這樣就能接受任何長度的字串。

用`character(len=:), allocatable`宣告的變數具有*延後決定的長度*：它會採用被指定給它的值的長度。回傳字串的函式通常這樣宣告它的結果，讓結果的長度剛好是需要的長度。這樣的函式需要`result`子句，它會給結果一個自己的名字，讓結果可以像其他變數一樣被宣告。在這個例子中，結果叫做`greeting`，而函式是把值指定給`greeting`，不是指定給`greet`：

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### 長度與空白

| 函式      | 結果                                             |
| ------------- | -------------------------------------------------- |
| `len(s)`      | `s`的長度，包含尾端的空白  |
| `trim(s)`     | `s`去掉尾端的空白                   |
| `adjustl(s)`  | 把`s`開頭的空白移到尾端   |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl`會保留字串的長度，所以`trim(adjustl(s))`會移除兩端的空白。

### 串接字串

`//`運算子會把兩個字串接在一起。結果的長度是兩者長度相加，所以第一個字串尾端的空白會留在中間：

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### 子字串

`s(i:j)`是`s`從位置`i`到位置`j`的部分，兩端都包含在內。位置從 1 開始，而且任一端都可以省略：

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

如果`j`小於`i`，子字串就是空的。否則兩個位置都必須落在字串範圍內：編譯器通常無法檢查，位置錯了就會得到錯誤的結果，甚至讓程式當掉。

### 搜尋

`index(s, sub)`會給出`sub`第一次出現在`s`中的位置，如果沒有出現就是`0`：

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### 比較字串

`==`和`/=`用來比較字串。比較兩個長度不同的字串之前，Fortran 會用空白把較短的補齊，所以尾端的空白不會造成差別：

```fortran
"abc" == "abc   "   ! => .true.
```
