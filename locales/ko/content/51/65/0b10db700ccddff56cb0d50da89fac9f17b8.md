# 소개

## 조건문

### 비교 연산자

Fortran에는 두 수를 비교해서 [불리언 개념][concept-booleans]에서 다룬 `logical` 결과를 내는 비교 연산자가 여섯 개 있어요:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

“같지 않음”은 `/=`이고, 다른 많은 언어의 `!=`와 달라요. Fortran에서 `!`는 주석을 시작해요.

비교에서 `integer`와 `double precision`이 섞이면, [숫자 개념][concept-numbers]에서 다룬 산술 연산에서처럼 `integer`가 먼저 변환돼요.

`double precision` 계산 결과는 거의 정확하지 않아요. 따라서 `==`로 비교하지 마세요.
대신 두 값의 차이가 *허용 오차*라고 하는 작은 수보다 작은지 확인해요. 예를 들어 `1.0d-9`는 0.000000001이에요:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

비교는 산술 연산 다음에, `.and.`와 `.or.` 같은 논리 연산자보다 먼저 적용돼요. 그래서 괄호를 쓰지 않아도 돼요:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

비교는 이어서 쓸 수 없어요. `1 <= n <= 5`는 컴파일 오류가 나는데, `if` 안에서는 `Syntax error in IF-expression`이라는 메시지만 나와요.
대신 `1 <= n .and. n <= 5`라고 써요.

### `if` 구문

`if` 구문은 조건이 참일 때만 문 블록을 실행해요.
조건은 항상 괄호 안에 쓰고, 뒤에 `then`을 붙여요.
조건은 반드시 `logical`이어야 해요. `n`이 `integer`인 `if (n)`은 컴파일 오류예요.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if` 블록은 추가 조건을 검사하고, `else` 블록은 그중 어느 조건도 참이 아닐 때 실행돼요.
Fortran은 조건을 위에서 아래로 검사하고, 처음으로 참이 된 조건의 블록만 실행해요.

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

함수에서는 모든 경로가 결과를 설정하도록 해야 해요.
그렇지 않으면 함수가 의미 없는 값을 반환할 수 있어요.

### `if` 문

문 하나만 실행할 때는 `then`이나 `end if` 없이 한 줄로 쓰는 형태가 있어요:

```fortran
if (n < 0) n = 0
```

이 형태에는 `else`를 쓸 수 없어요.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
