# Einleitung

Lean mischt Typen nie stillschweigend: Ein `Nat` ist kein `Int`, und eine Funktion, die ein `Int` erwartet, kann ein `Nat` nicht einfach so annehmen.
Manche Umwandlungen sind aber immer sicher, und Lean fügt sie für dich ein.
Diese automatischen Umwandlungen heißen Koerzierungen.

## Von `Nat` zu `Int`

Jede natürliche Zahl ist auch eine Ganzzahl, deshalb wandelt Lean ein `Nat` überall dort in ein `Int` um, wo ein `Int` gebraucht wird.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

In `steps + change` sieht Lean ein `Nat` und ein `Int`. Deshalb wandelt es `steps` um und führt die Addition auf `Int` aus.

## Der Pfeil `↑`

Wenn Lean Code mit einer Koerzierung anzeigt, markiert es die Umwandlung mit einem Pfeil, `↑`.
`#check` zeigt einen Ausdruck und seinen Typ an, ohne ihn auszuwerten.

```lean
#check steps + change -- ↑steps + change : Int
```

Um eine Koerzierung anzufordern, wo Lean sie nicht selbst erraten würde, schreibst du den gewünschten Typ in Klammern hinter den Wert: `(steps : Int)`.
Das nennt man eine Typzuschreibung.
Du musst `↑` nicht selbst schreiben: So zeigt Lean eine Koerzierung an, die es eingefügt hat.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

Die zweite Zeile bleibt bei `Nat`, wo die Subtraktion bei `0` endet.

## Wenn es keine Koerzierung gibt

Ein `Int` in ein `Nat` umzuwandeln ist nicht immer möglich: Was soll aus `-7` werden?
Also gibt es keine Koerzierung, und Lean meldet einen Fehler.
Die Umwandlung musst du selbst wählen:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` macht aus negativen Zahlen `0`, und `natAbs` entfernt das Vorzeichen.

## Koerzierungen für deine eigenen Typen

Eine Instanz von `Coe α β` sagt Lean, wie es ein `α` in ein `β` umwandelt.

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

Lean nutzt eine Koerzierung nur, wenn die Typen nicht zusammenpassen.
Wenn du den umgewandelten Wert direkt haben willst, schreibst du den Zieltyp als Typzuschreibung:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Nutze Koerzierungen nur für Umwandlungen, die immer sicher und nicht überraschend sind, wie diese hier.
