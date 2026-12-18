# Überblick

## Standardwerte

Ein Parameter kann einen Standardwert haben.
Schreib ihn nach dem Typ des Parameters, mit `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Wenn du ein Argument weglässt, das einen Standardwert hat, verwendet Lean den Standardwert.
Hier ist `scoreWithBonus 5` dasselbe wie `scoreWithBonus 5 1`.

Argumente werden weiterhin in der Reihenfolge übergeben.
Deshalb kannst du Argumente mit Standardwert nur am Ende eines Aufrufs weglassen.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Benannte Argumente

Du kannst ein Argument auch über den Namen seines Parameters übergeben, in der Form `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Dieser Aufruf behält den Standardwert von `width` bei, legt aber `height` fest.
Mit rein positionellen Argumenten gäbe es keine Möglichkeit, `width` zu überspringen.

Benannte Argumente kannst du in beliebiger Reihenfolge angeben und mit positionellen Argumenten mischen.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Benannte Argumente machen einen Aufruf außerdem leichter lesbar, weil sie sagen, was jeder Wert bedeutet.
