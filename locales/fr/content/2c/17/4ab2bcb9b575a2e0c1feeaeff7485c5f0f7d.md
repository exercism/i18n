# À propos

## Compare des nombres

Lean compare des nombres à l'aide des opérateurs suivants.

| opérateur | signification             | exemple           |
| --------- | ------------------------- | ----------------- |
| `==`      | égal à                    | `3 == 3 -- true`  |
| `!=`      | différent de              | `3 != 3 -- false` |
| `<`       | inférieur à               | `3 < 5 -- true`   |
| `<=`      | inférieur ou égal à       | `5 <= 5 -- true`  |
| `>`       | supérieur à               | `3 > 5 -- false`  |
| `>=`      | supérieur ou égal à       | `3 >= 5 -- false` |

Une comparaison peut être utilisée partout où un `Bool` est attendu.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=` peut aussi s'écrire `≤`, et `>=` peut aussi s'écrire `≥`.

## Les expressions `if`

`if` choisit entre deux valeurs, en fonction d'une condition.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

En Lean, `if` est une expression : elle a une valeur, comme `3 + 4` a une valeur.
C'est pourquoi `if` a toujours besoin d'un `else`.
Sans `else`, il n'y aurait pas de valeur lorsque la condition est fausse.

Les deux branches doivent avoir le même type : dans `ticketPrice`, `5` et `10` sont tous deux de type `Nat`.

La condition peut être n'importe quelle comparaison ou valeur `Bool`, y compris une valeur construite avec `&&`, `||` et `!`.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Plus de deux cas

Pour plus de deux cas, on place un autre `if` dans la branche `else`.
Cela s'écrit généralement `else if`.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

Les conditions sont évaluées de haut en bas, et la première qui est vraie détermine la valeur.
La deuxième branche n'est atteinte que lorsque `kg < 2` était faux, elle n'a donc pas besoin de vérifier `kg >= 2` à nouveau.
