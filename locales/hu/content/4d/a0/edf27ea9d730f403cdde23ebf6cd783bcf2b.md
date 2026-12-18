# Ismertetés

## Alapértelmezett értékek

A paraméternek lehet alapértelmezett értéke.
Az alapértelmezett értéket a paraméter típusa után, `:=` jellel írd le.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Ha kihagysz egy argumentumot, amelynek van alapértelmezett értéke, a Lean az alapértelmezett értéket használja.
Itt a `scoreWithBonus 5` ugyanaz, mint a `scoreWithBonus 5 1`.

Az argumentumokat továbbra is sorrendben adod át.
Ezért csak a hívás végén hagyhatsz ki alapértelmezett értékű argumentumokat.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Nevesített argumentumok

Egy argumentumot a paramétere nevével is átadhatsz, `(name := value)` formában.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Ez a hívás megtartja a `width` alapértelmezett értékét, de beállítja a `height` értékét.
Kizárólag pozíciós argumentumokkal nem lenne rá mód, hogy kihagyd a `width` paramétert.

A nevesített argumentumokat tetszőleges sorrendben adhatod meg, és keverheted a pozíciós argumentumokkal.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

A nevesített argumentumok a hívás olvasását is megkönnyítik, mert megmondják, mit jelentenek az egyes értékek.
