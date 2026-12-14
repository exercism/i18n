# 簡介

衍生型別（出自[衍生型別][concept-derived-types]概念）除了資料之外，也能包含程序。屬於某個型別的程序稱為*型別繫結程序*，很像 Python、Java 或 C++ 裡的方法。

## 將程序繫結到型別

型別會在型別定義中、`contains`那一行之後列出它的程序。程序本身則照平常的方式撰寫，放在模組自己的`contains`之後：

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

每一行`procedure`都是一個*繫結*。`procedure :: increment`會把副程式`increment`以自己的名稱繫結；`procedure :: total => counter_total`則把函式`counter_total`以`total`這個名稱繫結。

## 傳遞物件：`class`

每個繫結程序的第一個引數，就是呼叫該程序時所作用的值，稱為*傳遞物件*。它要用`class(counter)`宣告，而不是`type(counter)`：使用`type`會造成編譯錯誤。`class`也接受以`counter`為基礎建立的型別，這部分本概念不會涵蓋；目前請一律用`class`宣告傳遞物件。

`self`這個名稱只是一種慣例，就像 Python 一樣；Java 和 C++ 常用的`this`也很普遍。會修改物件的副程式要把它宣告為`intent(inout)`，只讀取物件的副程式則宣告為`intent(in)`。

## 呼叫型別繫結程序

型別繫結程序用`%`呼叫，就跟元件一樣。傳遞物件不在引數清單裡：它就是`%`前面的那個值。

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

函式一定要加括號，即使沒有引數也一樣：`c%total`會造成編譯錯誤。

其他引數照慣例接在括號裡。若為下面這個副程式加上`procedure :: add`繫結：

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)`會把 5 加到`c%count`。

引數也可以是同型別的另一個值，以`class(counter)`或`type(counter)`宣告：

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

加上`procedure :: same_count`繫結後，`a%same_count(b)`會比較`a`和`b`。

## 私有元件

宣告為`private`的元件，只有型別所屬模組裡的程式碼可以使用：

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

在模組之外，`c%count`現在會造成編譯錯誤，所以改變計數的唯一方法是透過`increment`和`add`，而讀取計數的唯一方法是`total`。這麼一來，計數要怎麼改變就由模組的程序決定：例如`add`可以忽略負數。

在模組之外，結構建構子不能為私有元件指定值。因此模組通常會提供一個函式來建立新值。它是普通的模組函式，不是繫結，因為這時還沒有可以呼叫它的值：

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
