# 介绍

## 错误

Fortran 没有异常：不像 Python、Java 和 JavaScript 那样有`try`和`catch`。
相反，可能失败的过程会通过一个实参，也就是*状态*，来报告发生了什么，调用方在调用后检查它。

### 状态实参

状态通常是子程序的一个`integer, intent(out)`实参。
按照惯例，`0`表示一切顺利，其他每个值都代表一种失败。

具名常量用`parameter`声明，就像[基础概念][concept-basics]中那样，为每个值取一个名字，这样过程和调用方都不需要记住这些数字：

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- 在过程的每条路径上都设置状态，包括成功的那条路径。
- 过程失败时，保持它的其他结果不变，就像`withdraw`不改动`balance`一样。

调用方在调用后检查状态，并决定接下来怎么做：

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

没有什么强制调用方查看状态，所以记得检查它。

### 消息

状态适合程序，因为程序需要决定怎么做，但人需要文字。
函数可以使用来自 [Select Case 概念][concept-select-case]的`select case`结构，以及来自[字符串概念][concept-strings]的`character(len=:), allocatable`结果，把状态变成消息：

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

子程序可以通过一个`character(len=:), allocatable, intent(out)`实参传回消息。
这样的实参在子程序开始时没有值，所以在读取它或向它追加内容之前，先给它一个值，比如`""`。

### 来自`read`的错误

从字符串进行`read`（见[字符串格式化概念][concept-string-formatting]）时，如果文本不是数字，程序会停止。
使用`iostat=`时，它会改为报告一个状态；如果一切顺利，这个状态是`0`：

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### 停止程序

`error stop`会立即结束整个程序，并报告一个错误：

```fortran
error stop "the account file is missing"
```

只把它用于程序无法恢复的错误。
供其他代码调用的过程应该改为报告状态，让调用方来决定。

在本 track 中，`error stop`会结束测试运行，所以后面的测试都不会运行；测试从不预期它出现。

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
