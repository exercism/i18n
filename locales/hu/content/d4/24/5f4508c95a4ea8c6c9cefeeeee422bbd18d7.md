# Bevezetés

A Fortran volt az első széles körben használt magas szintű programozási nyelv.
1957-ben jelent meg először, azóta is fejlesztik és széles körben használják, különösen tudományos számításokhoz.

Ez a kurzus a nyelv modern változatát használja, a Fortran 2008 szabványt.
A kódodat a GNU Fortran fordítóval, a GFortrannel fordítjuk le és teszteljük.

## Modulok

Ezen a kurzuson minden megoldás egy *modul*, azaz konstansok és függvények elnevezett tárolója.
A tesztek egy külön programban vannak, ami a te modulodat használja.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- Az `implicit none` arra utasítja a fordítót, hogy jelezzen hibát, ha elfelejtesz deklarálni egy nevet.
  Mindig tedd bele.
- A `contains` választja el a deklarációkat a függvényektől.
- A `!` megjegyzést indít, ami a sor végéig tart.
  Ebben a tantervben a kódpéldákban a `! =>` egy kifejezés értékét mutatja.

A feladat fájljai már tartalmazzák ezt a vázat.

## Deklarációk

A Fortran statikusan típusos: minden változónak rögzített típusa van, amit a változó használata előtt *deklarálsz*.
Ez a fogalom csak egy típust használ, az `integer`-t, egész számokhoz.

```fortran
integer :: width
```

A `parameter` attribútum konstansot deklarál.
Értéket kell adni neki, ami soha nem változhat:

```fortran
integer, parameter :: sides = 4
```

## Számítások

A `+`, a `-` és a `*` összead, kivon és szoroz, a zárójelek pedig úgy csoportosítanak, ahogy megszoktad.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Függvények

Íme egy modul egy konstanssal és két függvénnyel.
Az első egy négyzet kerületét számolja ki, a második pedig egy keret hosszát, amely a négyzeten kívül helyezkedik el, minden oldalon egy réssel:

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

A függvények meghívása ezeket az eredményeket adja:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- Az első sor az eredmény típusát adja meg, utána a függvény neve és argumentumai következnek.
- Minden deklaráció elöl van, bármilyen más utasítás előtt.
- Minden argumentumot is deklarálni kell.
  Az `intent(in)` azt jelenti, hogy a függvény csak olvassa.
- A függvény deklarálhat saját változókat is, például az `outer_length`-et, azokhoz az értékekhez, amelyekre közben szüksége van.
- Az eredmény beállításához a függvény saját nevének adj értéket.
  Nem írhatsz `return`-t értékkel, ahogy Pythonban, Java-ban vagy JavaScriptben szoktál.
- A függvények használhatják a modul konstansait, és tetszőleges sorrendben hívhatják egymást.

A szokás szerint a nevek kisbetűs szavak, amelyeket aláhúzásjel választ el, például `frame_length`.
