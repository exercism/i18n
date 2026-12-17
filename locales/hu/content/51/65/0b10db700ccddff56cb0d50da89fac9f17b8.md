# Bevezetés

## Feltételes elágazások

### Összehasonlító operátorok

A Fortrannak hat összehasonlító operátora van. Ezek két számot hasonlítanak össze, és `logical` eredményt adnak; erről a [Booleans fogalom][concept-booleans] szól:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

A „nem egyenlő” jele `/=`, nem pedig `!=`, mint sok más nyelvben: a Fortranban a `!` megjegyzést kezd.

Ha egy összehasonlítás `integer` és `double precision` értéket kever, előbb az `integer` alakul át, ugyanúgy, ahogy a [Számok fogalma][concept-numbers] szerinti aritmetikában.

A `double precision` számítások eredményei ritkán pontosak, ezért ne hasonlítsd össze őket a `==` operátorral.
Ehelyett ellenőrizd, hogy a különbségük kisebb-e egy kis számnál, amelyet *tűrésnek* nevezünk, például `1.0d-9`-nél, ami 0,000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

Az összehasonlítások az aritmetika után, a logikai operátorok, például a `.and.` és az `.or.` előtt értékelődnek ki, ezért ezekhez nem kell zárójel:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

Az összehasonlításokat nem lehet láncolni: az `1 <= n <= 5` fordítási hiba, amely egy `if`-ben csak ennyit ír: `Syntax error in IF-expression`.
Helyette ezt írd: `1 <= n .and. n <= 5`.

### Az `if` szerkezet

Az `if` szerkezet csak akkor futtat egy utasításblokkot, ha a feltétel igaz.
A feltétel mindig zárójelben áll, utána `then` következik.
A feltételnek `logical` típusúnak kell lennie: az `if (n)`, ahol `n` egy `integer`, fordítási hiba.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

Az `else if` blokkok további feltételeket vizsgálnak, az `else` blokk pedig akkor fut le, ha egyik feltétel sem igaz.
A Fortran fentről lefelé vizsgálja a feltételeket, és csak az első igaz feltétel blokkját futtatja.

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

Egy függvényben ügyelj arra, hogy minden végrehajtási útvonal beállítsa az eredményt.
Ellenkező esetben a függvény értelmetlen értéket adhat vissza.

### Az `if` elágazás

Egyetlen utasítás esetén van egysoros forma, `then` és `end if` nélkül:

```fortran
if (n < 0) n = 0
```

Nem lehet `else` ága.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
