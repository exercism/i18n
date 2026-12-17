# 소개

## 문자열

### `character` 타입

Fortran의 문자열 타입은 `character`라고 해요.
문자열 리터럴은 큰따옴표나 작은따옴표 사이에 써요:

```fortran
"Hello"
'Hello'
```

모든 `character` 값에는 *길이*가 있고, 이 길이는 타입의 일부예요.
`character(len=n)`으로 선언한 변수는 항상 정확히 `n`개의 문자를 담아요.
더 짧은 값은 뒤쪽이 공백으로 채워지고, 더 긴 값은 잘려요:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

`character :: initial`처럼 길이를 쓰지 않으면 길이는 1이에요.

상수는 `len=*`를 사용해 값에서 길이를 가져올 수 있어요:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

이 커리큘럼에서는 문자열인 결과를 큰따옴표로 표시해서 끝의 공백까지 볼 수 있어요.

### 문자열을 인자와 결과로 사용하기

문자열을 받는 함수는 `len=*`로 선언해서 어떤 길이의 문자열도 받을 수 있어요.

`character(len=:), allocatable`로 선언한 변수는 *지연된 길이*를 가져요. 어떤 값이 대입되든 그 값의 길이를 가져요.
문자열을 반환하는 함수는 보통 결과를 이렇게 선언해서 결과가 필요한 만큼의 길이를 갖게 해요.
이런 함수에는 `result` 절이 필요해요. `result` 절은 결과에 고유한 이름을 붙여 줘서 다른 변수처럼 선언할 수 있게 해요.
이 예제에서 결과의 이름은 `greeting`이고, 함수는 `greet`가 아니라 `greeting`에 값을 대입해서 결과를 설정해요:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### 길이와 공백

| 함수          | 결과                                               |
| ------------- | -------------------------------------------------- |
| `len(s)`      | `s`의 길이예요. 끝에 있는 공백도 포함해요.          |
| `trim(s)`     | 끝의 공백을 제거한 `s`                             |
| `adjustl(s)`  | 앞쪽 공백을 끝으로 옮긴 `s`                        |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl`은 문자열의 길이를 유지하므로, `trim(adjustl(s))`는 양쪽 끝의 공백을 모두 제거해요.

### 문자열 이어 붙이기

`//` 연산자는 두 문자열을 이어 붙여요.
결과의 길이는 두 문자열 길이의 합이에요. 그래서 첫 번째 문자열 끝의 공백은 중간에 남아요:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### 부분 문자열

`s(i:j)`는 `s`에서 `i`번째 위치부터 `j`번째 위치까지의 부분 문자열이고, 양 끝을 모두 포함해요.
위치는 1부터 시작하며, 양쪽 끝 중 하나는 생략할 수 있어요:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

`j`가 `i`보다 작으면 부분 문자열은 비어 있어요.
그렇지 않으면 두 위치 모두 문자열 범위 안에 있어야 해요. 컴파일러는 보통 이를 검사할 수 없고, 잘못된 위치를 주면 잘못된 결과가 나오거나 프로그램이 비정상 종료돼요.

### 검색

`index(s, sub)`는 `s`에서 `sub`가 처음 나타나는 위치를 알려 주고, 나타나지 않으면 `0`을 반환해요:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### 문자열 비교

`==`와 `/=`는 문자열을 비교해요.
길이가 다른 두 문자열을 비교하기 전에 Fortran은 더 짧은 문자열을 공백으로 채워요. 그래서 끝의 공백은 차이를 만들지 않아요:

```fortran
"abc" == "abc   "   ! => .true.
```
