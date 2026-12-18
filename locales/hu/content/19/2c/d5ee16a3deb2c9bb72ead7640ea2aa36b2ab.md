# Bevezetés

A Lean soha nem keveri csendben a típusokat: a `Nat` nem ugyanaz, mint az `Int`, és egy `Int`-et váró függvény nem fogadhat el `Nat`-et úgy, ahogy van.
De néhány konverzió mindig biztonságos, és a Lean beilleszti őket helyetted.
Ezeket az automatikus konverziókat automatikus típuskonverziónak nevezik.

## `Nat`-ből `Int`-be

Minden természetes szám egyben egész szám is, ezért a Lean `Nat`-et `Int`-té alakítja, ahol `Int`-re van szükség.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

A `steps + change` kifejezésben a Lean egy `Nat`-et és egy `Int`-et lát, ezért átalakítja a `steps`-et, és az összeadást `Int`-en végzi el.

## A `↑` nyíl

Amikor a Lean automatikus típuskonverzióval mutat kódot, a `↑` nyíllal jelöli az átalakítást.
A `#check` megmutat egy kifejezést és annak típusát, anélkül hogy kiértékelné.

```lean
#check steps + change -- ↑steps + change : Int
```

Ha olyan helyen szeretnél automatikus típuskonverziót kérni, ahol a Lean magától nem találná ki, írd a kívánt típust az érték után zárójelbe: `(steps : Int)`.
Ezt típusmegadásnak nevezik.
Neked nem kell kiírnod a `↑` jelet: a Lean így mutatja a beillesztett automatikus típuskonverziót.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

A második sor `Nat` típusú marad, ahol a kivonás megáll a `0`-nál.

## Amikor nincs automatikus típuskonverzió

Az `Int`-ből `Nat`-be való átalakítás nem mindig lehetséges: mi legyen a `-7`-ből?
Ezért nincs automatikus típuskonverzió, és a Lean hibát jelez.
A konverziót neked kell kiválasztanod:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

A `toNat` a negatív számokat `0`-vá alakítja, a `natAbs` pedig elhagyja az előjelet.

## Automatikus típuskonverziók saját típusokhoz

A `Coe α β` példány megmondja a Leannek, hogyan alakítson át egy `α`-t `β`-vá.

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

A Lean csak akkor használ automatikus típuskonverziót, ha a típusok nem egyeznek.
Ha közvetlenül az átalakított értéket szeretnéd, írd ki a céltípust típusmegadásként:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Csak olyan konverziókhoz használj automatikus típuskonverziót, amelyek mindig biztonságosak és nem meglepőek, mint ezek.
