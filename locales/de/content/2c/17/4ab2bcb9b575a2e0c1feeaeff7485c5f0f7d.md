# Überblick

## Zahlen vergleichen

Lean vergleicht Zahlen mit den folgenden Operatoren.

| Operator | Bedeutung                | Beispiel          |
| -------- | ------------------------ | ----------------- |
| `==`     | gleich                   | `3 == 3 -- true`  |
| `!=`     | ungleich                 | `3 != 3 -- false` |
| `<`      | kleiner als              | `3 < 5 -- true`   |
| `<=`     | kleiner oder gleich      | `5 <= 5 -- true`  |
| `>`      | größer als               | `3 > 5 -- false`  |
| `>=`     | größer oder gleich       | `3 >= 5 -- false` |

Ein Vergleich kann überall dort verwendet werden, wo ein `Bool` erwartet wird.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=` kann auch als `≤` geschrieben werden, und `>=` auch als `≥`.

## `if`-Ausdrücke

`if` wählt abhängig von einer Bedingung zwischen zwei Werten.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

In Lean ist `if` ein Ausdruck: Er hat einen Wert, so wie `3 + 4` einen Wert hat.
Deshalb braucht `if` immer ein `else`.
Ohne `else` gäbe es keinen Wert, wenn die Bedingung falsch ist.

Beide Zweige müssen denselben Typ haben.
In `ticketPrice` haben sowohl `5` als auch `10` den Typ `Nat`.

Die Bedingung kann jeder Vergleich oder `Bool`-Wert sein, auch einer, der mit `&&`, `||` und `!` gebildet wurde.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Mehr als zwei Fälle

Bei mehr als zwei Fällen setze ein weiteres `if` in den `else`-Zweig.
Das schreibt man meist als `else if`.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

Die Bedingungen werden von oben nach unten geprüft, und die erste, die zutrifft, wählt den Wert aus.
Der zweite Zweig wird nur erreicht, wenn `kg < 2` falsch war, deshalb muss er `kg >= 2` nicht noch einmal prüfen.
