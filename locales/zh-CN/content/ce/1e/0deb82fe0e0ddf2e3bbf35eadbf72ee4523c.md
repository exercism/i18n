# 简介

## 字符串

### `character`类型

Fortran 的字符串类型叫作`character`。
字符串字面量写在双引号或单引号之间：

```fortran
"Hello"
'Hello'
```

每个`character`值都有一个*长度*，它是其类型的一部分。
用`character(len=n)`声明的变量始终恰好保存`n`个字符。
较短的值会在末尾用空格补齐，较长的值则会被截短：

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

如果不指定长度，例如`character :: initial`，长度就是 1。

常量可以用`len=*`让自己的长度取自它的值：

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

在本教学大纲中，字符串形式的结果会用双引号显示，以便看出末尾的空格。

### 字符串作为实参和结果

接受字符串的函数会用`len=*`声明它，从而可以接受任意长度的字符串。

用`character(len=:), allocatable`声明的变量具有*延迟长度*：它的长度取自被赋给它的值。
返回字符串的函数通常这样声明它的结果，以便结果长度恰好是所需长度。
这样的函数需要`result`子句，它为结果提供一个自己的名字，以便可以像任何其他变量一样声明它。
在这个例子中，结果叫作`greeting`，函数通过给`greeting`赋值来设置它，而不是给`greet`赋值：

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### 长度和空格

| 函数          | 结果                                               |
| ------------- | -------------------------------------------------- |
| `len(s)`      | `s`的长度，包括末尾的所有空格                      |
| `trim(s)`     | 去掉末尾空格的`s`                                  |
| `adjustl(s)`  | 把开头空格移到末尾后的`s`                          |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl`会保持字符串的长度，因此`trim(adjustl(s))`会去掉两端的空格。

### 拼接字符串

`//`运算符拼接两个字符串。
结果的长度是两个字符串长度之和，因此第一个字符串末尾的空格会留在中间：

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### 子串

`s(i:j)`是`s`中从位置`i`到位置`j`的部分，两端都包含在内。
位置从 1 开始，任意一端都可以省略：

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

如果`j`小于`i`，子串就是空的。
否则，两个位置都必须在字符串范围内：编译器通常无法检查它们，错误的位置会给出错误的结果，或者导致崩溃。

### 查找

`index(s, sub)`给出`sub`首次出现在`s`中的位置，如果不存在则给出`0`：

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### 比较字符串

`==`和`/=`比较字符串。
在比较两个长度不同的字符串之前，Fortran 会用空格补齐较短的那个，因此末尾的空格不会有影响：

```fortran
"abc" == "abc   "   ! => .true.
```
