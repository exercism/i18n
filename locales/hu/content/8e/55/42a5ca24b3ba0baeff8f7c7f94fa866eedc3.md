# Bevezetés

A lineáris algebra a vektorok és mátrixok matematikája, a Fortran pedig beépített függvényeket kínál a leggyakoribb műveleteihez.

## Vektorok

Egy vektor, például egy pont vagy egy irány a síkon, egydimenziós tömb, rendszerint `double precision` típusú.
A vektorok összeadása és egy vektor számmal való szorzása elemenként működik, ahogy a [Tömbműveletek][concept-array-operations] fogalomnál is láthattad:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` és `norm2`

A `dot_product` két azonos méretű vektort szoroz össze elemenként, majd összeadja az eredményeket:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

Két egységnyi hosszú vektor skaláris szorzata 1, ha ugyanabba az irányba mutatnak, 0, ha merőlegesek egymásra, és -1, ha ellentétes irányba mutatnak.

A `norm2` egy vektor hosszát adja meg: az elemei négyzetösszegének négyzetgyökét.
Ha egy vektort elosztunk a hosszával, egy ugyanabba az irányba mutató, egységnyi hosszú vektort kapunk, amit a vektor *normalizálásának* nevezünk:

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

A `sum`-hoz hasonlóan a `norm2` is fogad egy `dim` argumentumot, így a `norm2(m, dim=1)` egy `m` mátrix minden oszlopának hosszát adja meg.

## Mátrixszorzás: `matmul`

Az `a * b` két mátrixot szoroz össze elemenként, ami nem a mátrixszorzat.
A `matmul(a, b)` ezzel szemben a mátrixszorzatot adja: az eredmény minden eleme az `a` egy sorának és a `b` egy oszlopának a skaláris szorzata.
Ezért az `a` oszlopainak száma meg kell egyezzen a `b` sorainak számával, az eredmény pedig az `a` sorainak és a `b` oszlopainak számával rendelkezik:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

A sor végén álló `&` a következő sorban folytatja az utasítást.

A `matmul` mátrixot vektorral is szoroz, a vektort pedig oszlopként kezeli:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Forgatás

Egy *forgatómátrixszal* való szorzás a sík vektorait forgatja el az origó körül.
Ez a mátrix egy θ szöggel forgatja el őket az óramutató járásával ellentétes irányba:

```text
cos θ   -sin θ
sin θ    cos θ
```

A `sin` és a `cos` a szöget *radiánban* várja: egy teljes kör 2π radián, a derékszög pedig π/2.
A Fortrannak nincs beépített konstansa π-re, de az `acos`, az inverz koszinusz megadja, hiszen az a szög, amelynek a koszinusza -1, éppen π.
Egy `parameter` konstans értékét ki lehet számítani egy ilyen beépített függvénnyel:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Az eredmények összehasonlítása

Ahogy a [Számok][concept-numbers] fogalom kifejti, a `double precision`-nel végzett számítások eredménye ritkán pontos, amint azt a `cos(pi / 2)` is mutatja.
Ezért inkább egy tűréshatárral hasonlítsd össze őket, ne a `==` operátorral:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
