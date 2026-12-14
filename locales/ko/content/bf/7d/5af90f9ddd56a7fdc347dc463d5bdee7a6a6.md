# 소개

[파생 타입 개념][concept-derived-types]에서 살펴본 파생 타입은 데이터뿐 아니라 프로시저도 담을 수 있어요.
타입에 속한 프로시저를 *타입 바인딩 프로시저*라고 부르는데, Python이나 Java, C++의 메서드와 아주 비슷해요.

## 타입에 프로시저 바인딩하기

타입은 타입 정의 안의 `contains` 줄 뒤에 자신의 프로시저를 나열해요.
프로시저 자체는 평소처럼 모듈의 `contains` 뒤에 작성해요.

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

각 `procedure` 줄은 하나의 *바인딩*이에요.
`procedure :: increment`는 서브루틴 `increment`를 자기 이름 그대로 바인딩해요.
`procedure :: total => counter_total`은 함수 `counter_total`을 `total`이라는 이름으로 바인딩해요.

## 전달 객체: `class`

바인딩된 각 프로시저의 첫 번째 인자는 그 프로시저를 호출한 값, 즉 *전달 객체*예요.
이 인자는 `type(counter)`가 아니라 `class(counter)`로 선언하는데, `type`을 쓰면 컴파일 오류가 나요.
`class`는 `counter`를 기반으로 만든 타입도 받아들이지만, 이 개념에서는 다루지 않아요. 지금은 전달 객체에 항상 `class`를 사용해요.

`self`라는 이름은 Python에서처럼 관례일 뿐이에요. Java나 C++에서처럼 `this`를 쓰는 경우도 많아요.
객체를 바꾸는 서브루틴은 `intent(inout)`으로, 값만 읽는 서브루틴은 `intent(in)`으로 선언해요.

## 타입 바인딩 프로시저 호출하기

타입 바인딩 프로시저는 컴포넌트처럼 `%`로 호출해요.
전달 객체는 인자 목록에 넣지 않아요. `%` 앞에 오는 값이 바로 전달 객체예요.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

함수는 인자가 없어도 괄호를 붙여야 해요. `c%total`은 컴파일 오류예요.

나머지 인자는 평소처럼 괄호 안에 이어서 써요.
다음 서브루틴에 `procedure :: add`로 바인딩했다면:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)`는 `c%count`에 5를 더해요.

인자로 같은 타입의 다른 값을 받을 수도 있는데, 이때는 `class(counter)` 또는 `type(counter)`로 선언해요:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

`procedure :: same_count`로 바인딩하면 `a%same_count(b)`는 `a`와 `b`를 비교해요.

## private 컴포넌트

`private`으로 선언한 컴포넌트는 그 타입이 속한 모듈의 코드에서만 사용할 수 있어요:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

이제 모듈 밖에서는 `c%count`가 컴파일 오류가 돼요. 그래서 count를 바꾸는 유일한 방법은 `increment`와 `add`를 거치는 것이고, 값을 읽는 유일한 방법은 `total`이에요.
덕분에 count가 어떻게 바뀔 수 있는지를 모듈의 프로시저가 결정할 수 있어요. 예를 들어 `add`는 음수를 무시하도록 만들 수도 있죠.

모듈 밖에서는 구조 생성자에 private 컴포넌트의 값을 줄 수 없어요.
그래서 모듈은 보통 새 값을 만들어 주는 함수를 함께 제공해요.
아직 호출할 대상 값이 없으므로 이 함수는 바인딩이 아니라 평범한 모듈 함수예요:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
