# 소개

Lean은 타입을 조용히 섞지 않아요. `Nat` 타입은 `Int` 타입이 아니고, `Int` 타입을 원하는 함수는 `Nat` 타입을 그대로 받을 수 없어요.
하지만 어떤 변환은 항상 안전해서, Lean이 알아서 넣어 줘요.
이런 자동 변환을 암시적 변환이라고 해요.

## `Nat`에서 `Int`로

모든 자연수는 정수이기도 하니, Lean은 `Int`가 필요한 곳마다 `Nat`을 `Int`로 변환해요.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

`steps + change`에서 Lean은 `Nat` 하나와 `Int` 하나를 보고, `steps`를 변환해서 `Int`끼리 덧셈을 해요.

## `↑` 화살표

Lean이 암시적 변환이 들어간 코드를 보여 줄 때는, 변환된 부분을 화살표 `↑`로 표시해요.
`#check`는 식을 평가하지 않고, 식과 그 타입을 보여 줘요.

```lean
#check steps + change -- ↑steps + change : Int
```

Lean이 알아서 추론하지 않을 곳에서 변환을 요청하려면, 값 뒤에 원하는 타입을 괄호 안에 써요: `(steps : Int)`.
이렇게 타입을 직접 밝히는 것을 타입 지정이라고 해요.
`↑`는 직접 쓸 필요가 없어요. Lean이 스스로 넣은 암시적 변환을 보여 주는 표시일 뿐이에요.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

두 번째 줄은 `Nat`에서 계산되기 때문에, 뺄셈이 `0`에서 멈춰요.

## 암시적 변환이 없을 때

`Int`를 `Nat`로 바꾸는 일이 항상 가능한 것은 아니에요. `-7`은 무엇이 되어야 할까요?
그래서 암시적 변환은 없고, Lean은 오류를 보고해요.
변환은 직접 선택해야 해요:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat`은 음수를 `0`으로 바꾸고, `natAbs`는 부호를 떼어내요.

## 직접 만든 타입의 암시적 변환

`Coe α β` 인스턴스는 Lean에게 `α`를 `β`로 바꾸는 방법을 알려 줘요.

```lean
structure Meters where
  value : Nat
  deriving Repr

structure Kilometers where
  value : Nat
  deriving Repr

instance : Coe Kilometers Meters where
  coe km := { value := km.value * 1000 }

def walk (distance : Meters) : String :=
  s!"walking {distance.value} m"

#eval walk ({ value := 3 } : Kilometers) -- "walking 3000 m"
```

Lean은 타입이 맞지 않을 때만 암시적 변환을 사용해요.
변환된 값을 바로 얻고 싶다면, 대상 타입을 타입 지정으로 써요:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

암시적 변환은 이 예시들처럼 항상 안전하고 놀랍지 않은 변환에만 사용해요.
