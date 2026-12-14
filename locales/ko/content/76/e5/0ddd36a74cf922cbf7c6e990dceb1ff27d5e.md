# 소개

새로운 파생 타입은 기존 타입을 *확장*할 수 있어요. 확장한 타입은 기존 타입의 모든 컴포넌트와 타입 바운드 프로시저로 시작하고, 여기에 자신만의 컴포넌트와 프로시저를 더할 수 있어요.
Python, Java, C++에서 상속이라고 부르는 것이 바로 이거예요.

## 타입 확장하기

`extends` 속성은 확장할 타입, 즉 *부모 타입*을 지정해요.

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

`bird`에는 `animal`에서 물려받은 `name`과 자신의 `can_fly`, 이렇게 두 컴포넌트가 있고, `animal`의 바인딩도 있어요.

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

`animal`에 바인딩된 프로시저는 `class(animal)`로 선언된 전달 객체를 받아요.
[타입 바운드 프로시저 개념][concept-type-bound-procedures]에서 다루듯이, `class`는 `animal`을 기반으로 만든 타입도 받아들이기 때문에 같은 `describe`가 `bird`에서도 동작해요.

확장된 타입은 자신만의 바인딩도 추가할 수 있어요. 예를 들어 `bird`에 `procedure :: fly`를 추가할 수 있죠.
그러면 `bird`와 `bird`를 확장한 타입만 `fly`를 가지게 돼요.

## 바인딩 재정의하기

확장된 타입은 같은 이름으로 새 프로시저를 바인딩해서 상속받은 프로시저를 자신의 프로시저로 대체할 수 있어요.

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

새 프로시저는 재정의하는 프로시저와 인자 구성이 같아야 해요. 이름, 타입, intent가 같아야 하고, 결과도 같은 타입을 반환해야 해요.
바뀌는 것은 전달 객체뿐이에요. `class(animal)`에서 `class(bird)`로 바뀌기 때문에 새 프로시저는 `bird`가 추가한 컴포넌트를 사용할 수 있어요.

이제 `polly%describe()`는 `"Polly is a bird that flies"`가 되고, 다른 동물은 여전히 `"... is an animal"`로 설명돼요.

## 다형성

`class(animal)`로 선언된 더미 인자는 `animal` 또는 `animal`을 확장한 어떤 타입이든 받아요.
프로시저가 이런 인자에서 바인딩을 호출하면, 실제 인자의 타입에 있는 바인딩이 실행돼요.

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

새 `polly`와 Rex라는 이름의 `animal`이 있다면, `introduce(polly, rex)`는 첫 번째 인자에 `bird_describe`를, 두 번째 인자에 `describe`를 호출해요.

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

같은 코드가 타입에 따라 다르게 동작해요. 이것을 *다형성*이라고 해요.

## 추상 타입과 지연 바인딩

때로는 부모 타입이 템플릿 역할만 하고, 모든 동물이 각자 자기 소리를 내는 구체적인 동물이어야 할 때가 있어요.
`abstract` 타입은 자체적인 값을 가질 수 없어요. 그래서 `type(animal) :: a`는 컴파일 오류가 돼요.
`abstract` 타입은 `deferred` 바인딩을 선언할 수 있어요. 이 바인딩에는 프로시저가 없고 *인터페이스*만 있어요. 즉, 모든 확장 타입의 프로시저가 가져야 할 인자와 결과를 정해요.

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

`abstract interface` 블록은 본문 없이 프로시저를 설명해요.
이 블록은 인터페이스에 이름을 붙여요. 여기서는 `sound_interface`인데, 바인딩의 `procedure(...)`가 바로 이 이름을 참조해요.
`import :: animal` 줄 덕분에 인터페이스는 블록 밖에서 정의된 `animal` 타입을 사용할 수 있어요.

`animal`을 확장하는 모든 타입은 반드시 `sound`를 재정의해야 해요. 그렇지 않으면 컴파일 오류가 돼요.

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
