# À propos

Lean est un langage fonctionnel, mais certains algorithmes sont plus simples à écrire sous forme de suite d'étapes. Lean permet aussi de les écrire dans ce style, au sein d'une fonction ordinaire.

## `Id.run do`

Un bloc `do` est une suite d'étapes, une par ligne.
`Id.run do` exécute ces étapes et renvoie le résultat final.
`return` indique quel est ce résultat.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Variables mutables

Dans un bloc `do`, `let mut` déclare une variable à laquelle on peut donner une nouvelle valeur avec `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Les valeurs elles-mêmes restent immuables.
`n := n - 3` ne modifie pas le nombre `10` ; cette instruction fait pointer le nom `n` vers un nouveau nombre.
Rien en dehors du bloc `do` ne voit ce changement.

## Boucles `for`

`for x in xs do` exécute son corps une fois pour chaque élément d'une liste.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Un intervalle permet de faire une boucle sur des nombres.
`0...n` compte de `0` jusqu'à `n` exclu.
`1...=n` compte de `1` jusqu'à `n` inclus.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Boucles `while`

`while` répète son corps tant qu'une condition reste vraie.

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

Lean ne vérifie pas qu'une boucle `while` se termine.
Si la condition ne devient jamais fausse, le programme tourne indéfiniment.

## Sors d'une boucle plus tôt

Dans une boucle, `continue` passe directement à l'itération suivante, et `break` quitte la boucle.
Une instruction `if` sans `else` est autorisée dans un bloc `do` : si la condition est fausse, il ne se passe rien.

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

`return` quitte toute la fonction d'un seul coup, même depuis le milieu d'une boucle.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
