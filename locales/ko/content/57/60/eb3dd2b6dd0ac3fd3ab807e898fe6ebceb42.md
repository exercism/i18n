# 소개

## 오류

Fortran에는 예외가 없어요. Python, Java, JavaScript에서처럼 `try`와 `catch`도 없죠.
대신 실패할 수 있는 프로시저는 인자를 통해 어떤 일이 있었는지, 즉 *상태*를 알려 주고, 호출한 쪽은 호출이 끝난 뒤 이를 확인해요.

### 상태 인자

상태는 보통 서브루틴의 `integer, intent(out)` 인자예요.
관례상 `0`은 모든 게 잘 처리됐다는 뜻이고, 다른 값은 각각 한 가지 종류의 실패를 나타내요.

[기초 개념][concept-basics]에서처럼 `parameter`로 선언하는 명명 상수는 각 값에 이름을 붙여 줘요. 덕분에 프로시저와 호출하는 쪽 모두 숫자를 기억할 필요가 없어요:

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

- 프로시저를 지나는 모든 경로에서, 성공한 경우까지 포함해 상태를 설정해요.
- 프로시저가 실패하면 다른 결과는 그대로 둬요. `withdraw`가 `balance`를 건드리지 않는 것처럼요.

호출한 쪽은 호출이 끝난 뒤 상태를 확인하고, 다음에 무엇을 할지 결정해요:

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

호출한 쪽이 상태를 꼭 확인하게 강제되는 건 아니니, 확인하는 걸 잊지 마세요.

### 메시지

상태는 무엇을 할지 결정해야 하는 프로그램에는 알맞지만, 사람에게는 말이 필요해요.
함수는 [Select Case 개념][concept-select-case]에서 배우는 `select case` 구문과 [문자열 개념][concept-strings]에서 배우는 `character(len=:), allocatable` 결과를 사용해 상태를 메시지로 바꿀 수 있어요:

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

서브루틴은 `character(len=:), allocatable, intent(out)` 인자를 통해 메시지를 돌려줄 수 있어요.
이런 인자는 서브루틴이 시작될 때 값을 가지고 있지 않으니, 읽거나 내용을 덧붙이기 전에 `""` 같은 값을 넣어 줘요.

### `read`에서 발생하는 오류

[문자열 서식 개념][concept-string-formatting]에서 배우는, 문자열에서 값을 읽는 `read`는 텍스트가 숫자가 아니면 프로그램을 멈춰요.
`iostat=`를 쓰면 대신 상태를 알려 주는데, 모든 게 잘 처리됐다면 `0`이에요:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### 프로그램 중단하기

`error stop`은 프로그램 전체를 즉시 끝내고 오류를 보고해요:

```fortran
error stop "the account file is missing"
```

프로그램이 복구할 수 없는 오류에만 사용해요.
다른 곳에서 호출하는 프로시저라면 대신 상태를 보고하고, 호출한 쪽이 결정하게 해야 해요.

이 트랙에서는 `error stop`이 테스트 실행을 끝내므로 뒤의 테스트는 실행되지 않아요. 테스트는 `error stop`을 기대하지 않아요.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
