# 소개

프로시저는 다른 프로시저를 인자로 받아서 호출할 수 있어요.
이 덕분에 하나의 프로시저가 여러 방식으로 일을 할 수 있어요. 배열의 모든 원소에 어떤 함수든 적용하거나, 어떤 검사를 통과하는 원소의 개수를 세거나, 어떤 곡선 아래의 넓이를 구할 수 있죠.

Python, JavaScript, Julia 같은 언어는 함수를 값으로 취급해요. 그래서 함수를 변수에 저장하고, 다른 함수에서 반환하고, 그 자리에서 익명 함수나 람다로 작성할 수 있어요.
Fortran은 조금 더 제한적이에요.

- 프로시저를 인자로 넘길 수 있어요. 이 개념에서 다루는 내용이 바로 이것이에요.
- 익명 함수나 람다가 없어요. 따라서 넘기는 모든 프로시저는 평소처럼 작성하고 이름을 붙여야 해요.
- 프로시저는 다른 프로시저를 반환할 수 없어요. 프로시저를 담는 변수에 가장 가까운 것은 *프로시저 포인터*인데, 이 커리큘럼에서는 다루지 않아요.

그래서 Fortran의 프로시저 인자는 Python의 함수보다 C의 함수 포인터에 더 가까워요.

## 프로시저 넘기기

다음은 배열의 모든 원소에 다른 함수 `f`를 적용하는 함수예요. Python과 JavaScript의 `map`이 하는 일과 비슷하죠:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

인자 `f`는 `interface` 블록으로 선언해요.
이 블록은 함수의 첫 줄과 선언 부분을 본문 없이 반복해요. 즉, `f`가 어떤 종류의 함수여야 하는지 알려 주죠. 여기서는 `integer`를 받아 `integer`를 반환하는 함수예요.
`apply_to_all` 안에서 `f`는 다른 함수처럼 호출해요.

호출하는 쪽에서는 함수 이름을 괄호나 인자 없이 넘겨요:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

컴파일러는 넘긴 함수가 인터페이스와 맞는지 확인해요. 인자, 인자의 타입과 intent, 결과의 타입까지 확인하죠.
맞지 않으면 컴파일 오류가 나요. 예를 들어 `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))` 같은 오류가 발생해요.

서브루틴도 같은 방식으로 넘길 수 있어요. 인터페이스 블록에 `subroutine`을 두면 돼요.

## 추상 인터페이스

프로시저 인자마다 인터페이스 블록을 일일이 적다 보면 금방 반복처럼 느껴져요.
*추상 인터페이스*는 `contains` 앞에 모듈에서 한 번 선언해 두면 인터페이스에 이름을 붙여 줘요:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

`int_function`과 `int_test`는 실제 함수의 이름이 아니라 인터페이스의 이름이에요.
그다음 `procedure` 선언으로 그 인터페이스를 가진 인자를 선언해요:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test`는 `test`에 대한 인터페이스 블록과 같은 뜻이지만 더 짧아요. 그리고 검사를 받는 모든 프로시저가 이 선언을 함께 쓸 수 있어요.

## 예제: 수치 적분

프로시저 인자는 과학 계산 코드에서 오래전부터 흔히 쓰는 패턴이에요. 이런 코드에서는 어떤 함수에도 통하는 계산이 자주 필요하죠.
사다리꼴 공식은 얇은 사다리꼴의 넓이를 더해서 곡선 아래의 넓이를 근사해요:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## 선택적 프로시저 인자

프로시저 인자는 [선택적 인자 개념][concept-optional-arguments]에서처럼 `optional`로 지정할 수 있어요. 그러면 `present`로 그 인자가 전달되었는지 알 수 있어요:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## 순수 프로시저 인자

[원소별 프로시저 개념][concept-elemental-procedures]에서 다루는 순수 프로시저는 순수 프로시저만 호출할 수 있어요. 프로시저 인자도 마찬가지죠.
따라서 인터페이스에 `pure`라고 적어야 해요:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

인자를 `procedure(int_function)`으로 선언한 순수 프로시저는 컴파일 오류가 나요. 오류는 `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`예요.
그리고 인터페이스에 `pure`라고 되어 있는데 순수하지 않은 함수를 넘겨도 인터페이스가 맞지 않아요.

## 넘길 수 있는 것

- 모듈 안의 모든 프로시저는 함수든 서브루틴이든 인터페이스와 맞기만 하면 넘길 수 있어요.
- 직접 작성한 원소별 프로시저는 넘길 수 없어요. 컴파일 오류가 나요: `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  대신 원소별이 아닌 함수나 순수 함수를 작성해서 넘겨요.
- 일부 내장 함수만 넘길 수 있고, 그마저도 호출하는 프로시저 안에 `intrinsic :: dsqrt` 같은 `intrinsic` 선언이 있어야 해요.
  넘기는 이름은 한 가지 타입에 대한 *특정* 이름이어야 해요. `sqrt`는 기본 `real`의 제곱근을 넘기므로, `double precision`에는 `dsqrt`를 쓰고, `integer`의 절댓값에는 `iabs`를 써요.
  `max`나 `min`처럼 많은 내장 함수는 아예 넘길 수 없어요: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  보통은 내장 함수를 직접 만든 함수로 감싼 뒤 그 함수를 넘기는 편이 더 간단해요.

### 내부 프로시저

프로시저는 `contains` 문과 자신의 `end` 문 사이에 자기만의 프로시저를 품을 수 있어요.
이 *내부 프로시저*는 자신을 담고 있는 프로시저의 변수를 사용할 수 있고, Fortran 2008부터는 인자로 넘길 수도 있어요:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

`times_factor`는 `scaled_sum`의 인자인 `factor`를 사용해요. 이는 Fortran이 클로저에 가장 가깝게 다가가는 방식이죠.
하지만 GFortran은 이런 호출을 스택에 작은 코드 조각을 올려서 만들고, 링커는 프로그램에 `requires executable stack`이라는 경고를 내요.
일부 시스템은 이런 프로그램 실행을 거부하기 때문에, 내부 프로시저를 인자로 넘길 때는 주의해요.

## 더 읽을거리

- [Fortran-lang: 프로시저][ref-fortran-organising-code]
- [Intel Fortran: 추상 인터페이스][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE` 선언][web-intel-procedure]
- [위키백과: 고차 함수][wiki-higher-order-function]
- [위키백과: 사다리꼴 공식][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
