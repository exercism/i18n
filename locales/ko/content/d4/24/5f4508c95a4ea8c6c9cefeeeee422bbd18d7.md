# 소개

Fortran은 널리 사용된 최초의 고급 프로그래밍 언어예요.
1957년에 처음 등장했고, 지금도 개발되며 널리 쓰이고 있어요. 특히 과학 계산 분야에서요.

이 트랙에서는 언어의 현대적인 모습인 Fortran 2008 표준을 사용해요.
코드는 GNU Fortran 컴파일러인 GFortran으로 컴파일하고 테스트해요.

## 모듈

이 트랙에서 각 풀이는 *모듈*이에요. 모듈은 상수와 함수를 담는, 이름이 붙은 컨테이너예요.
테스트는 별도의 프로그램에 들어 있고, 이 프로그램이 모듈을 사용해요.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none`은 이름 선언을 잊었을 때 컴파일러가 오류를 보고하도록 해요.
  항상 넣어요.
- `contains`는 선언 부분과 함수 부분을 나눠 줘요.
- `!`은 주석을 시작하고, 주석은 그 줄 끝까지 이어져요.
  이 강의 자료에서는 코드 예제의 `! =>`가 식의 값을 보여 줘요.

연습 문제 파일에는 이미 이런 기본 구조가 들어 있어요.

## 선언

Fortran은 정적 타입 언어예요. 각 변수는 타입이 고정되어 있고, 변수를 사용하기 전에 타입을 *선언*해야 해요.
이 개념에서는 정수를 나타내는 `integer` 타입 하나만 사용해요.

```fortran
integer :: width
```

`parameter` 속성은 상수를 선언해요.
상수에는 값을 반드시 지정해야 하고, 그 값은 절대 바뀌지 않아요.

```fortran
integer, parameter :: sides = 4
```

## 산술 연산

`+`, `-`, `*`는 각각 더하기, 빼기, 곱하기를 하고, 괄호는 예상하는 대로 계산 순서를 묶어 줘요.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## 함수

상수 하나와 함수 두 개가 있는 모듈을 볼까요.
첫 번째 함수는 정사각형의 둘레를 구하고, 두 번째 함수는 정사각형 바깥에 각 변마다 간격을 두고 둘러싼 테두리의 둘레를 구해요.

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

함수를 호출하면 다음과 같은 결과가 나와요.

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- 첫 줄에는 결과의 타입을 쓰고, 그다음에 함수 이름과 인자를 써요.
- 모든 선언은 다른 문보다 먼저 와요.
- 인자도 각각 선언해야 해요.
  `intent(in)`은 함수가 그 인자를 읽기만 한다는 뜻이에요.
- 함수는 `outer_length`처럼 계산 과정에서 필요한 값을 담을 변수를 직접 선언할 수 있어요.
- 결과를 정하려면 함수 이름 자체에 값을 대입해요.
  Python, Java, JavaScript에서처럼 값을 담아 `return`을 쓸 수는 없어요.
- 함수는 모듈의 상수를 사용할 수 있고, 서로를 순서에 상관없이 호출할 수 있어요.

관례적으로 이름은 `frame_length`처럼 소문자 단어를 밑줄로 이어 붙여 지어요.
