# Bevezetés

A [származtatott típusok][concept-derived-types] fogalmában megismert származtatott típus az adatok mellett eljárásokat is tárolhat.
A típushoz tartozó eljárást *típushoz kötött eljárásnak* nevezzük, nagyon hasonlóan a Python, Java vagy C++ metódusaihoz.

## Eljárás hozzákötése egy típushoz

A típus a `contains` sor után, a típusdefiníción belül sorolja fel az eljárásait.
Magukat az eljárásokat a szokásos módon írjuk meg, a modul saját `contains` sora után:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

Minden `procedure` sor egy *kötés*.
A `procedure :: increment` a saját nevén köti be az `increment` szubrutint.
A `procedure :: total => counter_total` pedig `total` néven köti be a `counter_total` függvényt.

## Az átadott objektum: `class`

Minden kötött eljárás első argumentuma az az érték, amelyre az eljárást meghívjuk: az *átadott objektum*.
Ezt `class(counter)`-ként kell deklarálni, nem `type(counter)`-ként: a `type` használata fordítási hiba.
A `class` olyan típusokat is elfogad, amelyek a `counter`-re épülnek; ezekkel ez a fogalom nem foglalkozik, egyelőre mindig `class`-t használj az átadott objektumhoz.

A `self` név csak konvenció, akárcsak Pythonban; a `this` is gyakori, ahogy Java-ban és C++-ban.
Az az alprogram, amely módosítja az objektumot, `intent(inout)`-ként deklarálja, amely pedig csak olvassa, `intent(in)`-ként.

## Típushoz kötött eljárás meghívása

A típushoz kötött eljárást a `%` jellel hívjuk meg, akárcsak egy komponenst.
Az átadott objektum nem szerepel az argumentumlistában: az az érték, amely a `%` előtt áll.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

A függvénynél a zárójelek akkor is kellenek, ha nincs argumentum: a `c%total` fordítási hiba.

A többi argumentum a szokásos módon, a zárójelek között következik.
Ha ehhez az alprogramhoz egy `procedure :: add` kötés tartozik:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

A `call c%add(5)` hozzáad 5-öt a `c%count` értékéhez.

Egy argumentum lehet ugyanannak a típusnak egy másik értéke is, amelyet `class(counter)`-ként vagy `type(counter)`-ként deklarálunk:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

`procedure :: same_count` kötéssel az `a%same_count(b)` összehasonlítja `a`-t `b`-vel.

## Privát komponensek

Egy `private`-ként deklarált komponenst csak a típus saját moduljában lévő kód használhat:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

A modulon kívül a `c%count` mostantól fordítási hiba, így a számlálót csak az `increment` és az `add` segítségével lehet módosítani, kiolvasni pedig csak a `total`-lal.
Így a modul eljárásai dönthetik el, hogyan változhat a számláló: az `add` például figyelmen kívül hagyhatja a negatív számot.

Egy struktúra-konstruktornak a modulon kívül nem adhatunk értéket egy privát komponenshez.
Ezért a modul általában biztosít egy függvényt, amely új értéket hoz létre.
Ez egy közönséges modulfüggvény, nem kötés, hiszen még nincs érték, amire meghívhatnánk:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
