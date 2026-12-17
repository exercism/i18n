# 簡介

## 錯誤

Fortran 沒有例外：不像 Python、Java 和 JavaScript 有`try`和`catch`。取而代之的是，可能會失敗的程序會透過一個引數，也就是*狀態*，回報發生了什麼事，而呼叫端會在呼叫後檢查它。

### 狀態引數

狀態通常是副程式的`integer, intent(out)`引數。
依照慣例，`0`代表一切順利，其他每個值則代表某一種失敗。

具名常數以`parameter`宣告，如同[基礎概念][concept-basics]所示，為每個值命名，讓程序和呼叫端都不必記住這些數字：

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

- 在程序中的每一條路徑上都設定狀態，包括成功的那條路徑。
- 程序失敗時，讓它的其他結果保持不變，就像`withdraw`不會更動`balance`一樣。

呼叫端會在呼叫後檢查狀態，並決定接下來要做什麼：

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

沒有什麼能強制呼叫端查看狀態，所以記得要檢查。

### 訊息

狀態適合程式使用，因為程式必須決定要怎麼做，但人需要的是文字。
函式可以使用 [Select Case 概念][concept-select-case]中的`select case`構造，以及來自[字串概念][concept-strings]的`character(len=:), allocatable`結果，把狀態轉換成訊息：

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

副程式可以透過`character(len=:), allocatable, intent(out)`引數傳回訊息。
這樣的引數在副程式開始時沒有值，所以在讀取它或往裡面加入內容之前，先給它一個值，例如`""`。

### `read`的錯誤

從字串讀取的`read`（來自[字串格式化概念][concept-string-formatting]）會在文字不是數字時終止程式。
加上`iostat=`之後，它會改為回報狀態；如果一切順利，該狀態就是`0`：

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### 終止程式

`error stop`會立刻結束整個程式，並回報錯誤：

```fortran
error stop "the account file is missing"
```

只用於程式無法從中復原的錯誤。
由其他程式呼叫的程序應該改為回報狀態，讓呼叫端決定怎麼做。

在這個學習軌道上，`error stop`會終止測試執行，因此後續測試都不會執行；測試也從來不會預期會遇到它。

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
