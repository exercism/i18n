# A fogalomról

## Számok összehasonlítása

A Lean a következő operátorokkal hasonlítja össze a számokat.

| operátor | jelentés                 | példa             |
| -------- | ------------------------ | ----------------- |
| `==`     | egyenlő                  | `3 == 3 -- true`  |
| `!=`     | nem egyenlő              | `3 != 3 -- false` |
| `<`      | kisebb, mint             | `3 < 5 -- true`   |
| `<=`     | kisebb vagy egyenlő      | `5 <= 5 -- true`  |
| `>`      | nagyobb, mint            | `3 > 5 -- false`  |
| `>=`     | nagyobb vagy egyenlő     | `3 >= 5 -- false` |

Az összehasonlítást bárhol használhatod, ahol `Bool` típusú értéket várunk.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

A `<=` jelet `≤` alakban is írhatod, a `>=` jelet pedig `≥` alakban.

## `if` kifejezések

Az `if` egy feltételtől függően két érték közül választ.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

A Leanben az `if` kifejezés, tehát van értéke. Ugyanígy a `3 + 4`-nek is van értéke.
Ezért az `if` mindig igényel egy `else`-t.
Enélkül nem lenne értéke, amikor a feltétel hamis.

Mindkét ágnak azonos típusúnak kell lennie.
A `ticketPrice` függvényben az `5` és a `10` is `Nat` típusú.

A feltétel lehet bármilyen összehasonlítás vagy `Bool` érték, beleértve az olyat is, amelyet `&&`, `||` és `!` használatával építettél.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Kettőnél több eset

Kettőnél több esetnél tegyél még egy `if`-et az `else` ágba.
Ezt általában `else if` alakban írjuk.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

A feltételeket fentről lefelé ellenőrzi a program, és az első teljesülő feltétel választja ki az értéket.
A második ághoz csak akkor jutunk el, ha a `kg < 2` hamis volt, ezért nem kell újra ellenőrizni a `kg >= 2` feltételt.
