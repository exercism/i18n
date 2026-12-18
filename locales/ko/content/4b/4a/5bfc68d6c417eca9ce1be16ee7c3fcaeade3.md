# 개요

Lean은 함수형 언어지만, 어떤 알고리즘은 단계를 나열하는 방식으로 쓰는 게 가장 쉬워요. Lean에서는 평범한 함수 안에서도 그런 스타일로 코드를 작성할 수 있어요.

## `Id.run do`

`do` 블록은 한 줄에 한 단계씩 나열한 단계의 연속이에요. `Id.run do`는 그 단계들을 실행하고 최종 결과를 반환해요. `return`은 그 결과가 무엇인지 알려줘요.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## 변경 가능한 변수

`do` 블록 안에서 `let mut`는 `:=`로 새로운 값을 넣을 수 있는 변수를 선언해요.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

값 자체는 여전히 불변이에요. `n := n - 3`은 숫자 `10`을 바꾸는 게 아니라, 이름 `n`이 새로운 숫자를 가리키게 해요. `do` 블록 바깥에서는 이런 변화를 볼 수 없어요.

## `for`문

`for x in xs do`는 배열의 원소마다 본문을 한 번씩 실행해요.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

범위를 쓰면 숫자를 도는 루프를 만들 수 있어요. `0...n`은 `0`부터 `n` 바로 앞까지 세고, `1...=n`은 `1`부터 `n`까지 세요.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while`문

`while`은 조건이 참인 동안 본문을 반복해요.

```lean
def halvings (n : Nat) : Nat := Id.run do
  let mut value := n
  let mut steps := 0
  while value > 1 do
    value := value / 2
    steps := steps + 1
  return steps

#eval halvings 100 -- 6
```

Lean은 `while` 루프가 끝나는지 확인하지 않아요. 조건이 거짓이 되지 않으면 프로그램은 영원히 실행돼요.

## 루프를 일찍 빠져나오기

루프 안에서 `continue`는 다음 차례로 건너뛰고, `break`는 루프를 빠져나와요. `do` 블록 안에서는 `else`가 없는 `if`도 쓸 수 있어요. 조건이 거짓이면 아무 일도 일어나지 않아요.

```lean
def sumUntilZero (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    if x == 0 then break
    if x % 2 == 1 then continue
    total := total + x
  return total

#eval sumUntilZero [2, 3, 4, 0, 6] -- 6
```

`return`은 루프 한가운데에서도 함수 전체를 한 번에 빠져나와요.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
