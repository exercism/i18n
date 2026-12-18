# Bevezetés

## Tömbmaszkok

A *maszk* egy `logical` tömb, amely egy másik tömb néhány elemét választja ki, azokat, ahol a maszk értéke `.true.`.
Egy egész tömbön végzett összehasonlítás maszkot ad, ahogy a [Tömbműveletek fogalom][concept-array-operations] esetében is:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Sok beépített függvény, például a `mod`, szintén működik a tömb minden elemén, a `.and.`, `.or.` és `.not.` pedig elemenként kombinálja a maszkokat:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### A `mask` argumentum

Az olyan redukciós függvények, mint a `sum`, `product`, `maxval` és `minval`, fogadnak egy opcionális `mask` argumentumot, amelynek hatására csak azokat az elemeket használják, ahol a maszk `.true.`.
A nevét ki kell írni, `mask=`, ahogy a `maxloc` esetében a `dim=`-et is:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Elemek kiválasztása: `pack`

A `pack(array, mask)` olyan új tömböt ad, amely azokat az elemeket tartalmazza, ahol a maszk `.true.`, az eredeti sorrendjükben:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

Az eredmény mérete a maszkban lévő `.true.` elemek száma, amit a `count` ad meg.

### Választás elemenként: `merge` és `where`

A `merge(tsource, fsource, mask)` minden elemnél a `tsource` megfelelő elemét választja, ha a maszk `.true.`, és a `fsource` elemét, ha `.false.`.
Egyetlen érték úgy számít, mintha minden elemben az az érték állna:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

A `where` utasítás ugyanezt a feladatot tömb módosításával végzi el: csak azokhoz az elemekhez rendel értéket, ahol a maszk `.true.`, a többit pedig érintetlenül hagyja.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Keresés: `findloc`

A `findloc(array, value, dim=1)` az első olyan elem pozícióját adja meg, amely egyenlő a `value` értékkel, vagy `0`-t, ha nincs ilyen.
Ahogy a `maxloc` esetében, a `dim=1` itt is egyetlen `integer` értéket ad vissza:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Ha egy maszkban a `.true.` értéket keressük, az első olyan elemet találjuk meg, amely teljesíti a feltételt:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
