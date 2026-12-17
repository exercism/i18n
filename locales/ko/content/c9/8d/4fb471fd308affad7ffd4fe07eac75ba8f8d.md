# 소개

## select case

### `select case` 구문

하나의 값을 여러 상수와 비교해야 할 때는 [조건문 개념][concept-conditionals]에서 배운 `else if` 블록을 여러 개 잇는 것보다 `select case` 구문이 더 명확할 때가 많아요.

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

`select case` 뒤에 오는 값이 *선택자*예요. Fortran은 그 값과 일치하는 `case`의 블록을 실행한 다음, `end select` 뒤로 이어서 넘어가요.

- `case`에는 쉼표로 구분해 여러 값을 나열할 수 있어요.
- 다른 `case`가 하나도 일치하지 않으면 `case default`가 실행돼요. 이게 없으면 아무것도 일치하지 않을 때 아무 블록도 실행되지 않아요.
- C와 JavaScript의 `switch`, 그리고 Java의 전통적인 `switch`와 달리 한 블록이 다음 블록으로 이어서 실행되는 일이 없어서 `break`가 필요 없어요.
- 같은 값이 두 개 이상의 `case`에 나타날 수는 없어요. 컴파일러가 오류를 알려줘요.

### 범위

`case`는 콜론으로 쓴 범위와도 일치시킬 수 있는데, 양쪽 끝값을 모두 포함해요. 양쪽 끝 중 하나는 생략할 수 있어요.

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### 문자열

선택자는 `integer`, `character`, `logical` 중 하나여야 하고, 실수는 안 돼요. 문자열 선택자는 [문자열 개념][concept-strings]에서 배운 것처럼 `==`가 비교하는 방식으로 각 값과 비교돼요.

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

각 `case`에 들어가는 값은 리터럴 같은 상수여야 해요. 변수는 쓸 수 없어요.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
