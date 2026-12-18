# 개요

## 숫자 비교하기

Lean에서는 다음 연산자로 숫자를 비교해요.

| 연산자 | 의미 | 예시 |
| -------- | ------------------------ | ----------------- |
| `==` | 같음 | `3 == 3 -- true` |
| `!=` | 다름 | `3 != 3 -- false` |
| `<` | 작음 | `3 < 5 -- true` |
| `<=` | 작거나 같음 | `5 <= 5 -- true` |
| `>` | 큼 | `3 > 5 -- false` |
| `>=` | 크거나 같음 | `3 >= 5 -- false` |

비교식은 `Bool`이 필요한 곳이라면 어디에든 쓸 수 있어요.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=`는 `≤`로도 쓸 수 있고, `>=`는 `≥`로도 쓸 수 있어요.

## `if` 표현식

`if`는 조건에 따라 두 값 중 하나를 골라요.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

Lean에서 `if`는 표현식이에요. `3 + 4`에 값이 있듯이 `if`에도 값이 있어요.
그래서 `if`에는 항상 `else`가 필요해요.
`else`가 없으면 조건이 거짓일 때 돌려줄 값이 없거든요.

두 갈래는 타입이 같아야 해요.
`ticketPrice`에서는 `5`와 `10`이 둘 다 `Nat` 타입이에요.

조건에는 어떤 비교식이나 `Bool` 값이든 올 수 있어요. `&&`, `||`, `!`로 만든 값도 마찬가지예요.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## 경우가 세 가지 이상일 때

경우가 두 가지보다 많으면 `else` 갈래 안에 `if`를 하나 더 넣어요.
보통은 `else if`로 써요.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

조건은 위에서부터 아래로 차례로 확인하고, 처음 참이 되는 조건이 값을 골라요.
두 번째 갈래는 `kg < 2`가 거짓일 때만 도달하니 `kg >= 2`를 다시 확인할 필요가 없어요.
