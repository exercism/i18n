# Introduzione

Lean non mescola mai i tipi in silenzio: un `Nat` non è un `Int` e una funzione che vuole un `Int` non può accettare un `Nat` così com'è.
Alcune conversioni però sono sempre sicure e Lean le inserisce per te.
Queste conversioni automatiche si chiamano coercizioni.

## Da `Nat` a `Int`

Ogni numero naturale è anche un numero intero, quindi Lean converte un `Nat` in un `Int` ogni volta che serve un `Int`.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

In `steps + change`, Lean vede un `Nat` e un `Int`, quindi converte `steps` ed esegue l'addizione su `Int`.

## La freccia `↑`

Quando Lean mostra del codice che contiene una coercizione, segnala la conversione con una freccia, `↑`.
`#check` mostra un'espressione e il suo tipo senza valutarla.

```lean
#check steps + change -- ↑steps + change : Int
```

Per chiedere una coercizione dove Lean non la dedurrebbe, scrivi il tipo che vuoi dopo il valore, tra parentesi: `(steps : Int)`.
Questa si chiama ascrizione di tipo.
Non devi scrivere `↑` di persona: è il modo in cui Lean mostra una coercizione che ha inserito.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

La seconda riga resta su `Nat`, dove la sottrazione si ferma a `0`.

## Quando non c'è una coercizione

Convertire un `Int` in un `Nat` non è sempre possibile: in che cosa dovrebbe trasformarsi `-7`?
Quindi non esiste una coercizione e Lean segnala un errore.
Devi scegliere tu una conversione:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` trasforma i numeri negativi in `0`, mentre `natAbs` elimina il segno.

## Coercizioni per i tipi che definisci

Un'istanza `Coe α β` indica a Lean come trasformare un `α` in un `β`.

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

Lean usa una coercizione solo quando i tipi non corrispondono.
Se vuoi direttamente il valore convertito, scrivi il tipo di destinazione come ascrizione:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Usa le coercizioni solo per conversioni che sono sempre sicure e prevedibili, come queste.
