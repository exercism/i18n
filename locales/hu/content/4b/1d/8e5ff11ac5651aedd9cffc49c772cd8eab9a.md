# A fogalomról

Egy eljárás argumentumként kaphat egy másik eljárást, és meg is hívhatja azt.
Így egyetlen eljárás sokféleképpen elvégezhet egy feladatot: bármely függvényt alkalmazhat egy tömb minden elemére, megszámolhatja azokat az elemeket, amelyek megfelelnek egy tetszőleges feltételnek, vagy kiszámíthatja bármely görbe alatti területet.

Az olyan nyelvek, mint a Python, a JavaScript és a Julia, a függvényeket értékként kezelik: változókban tárolhatók, más függvényekből visszaadhatók, és a helyszínen névtelen függvényként vagy lambdaként is felírhatók.
A Fortran ebben korlátozottabb:

- egy eljárás argumentumként átadható, és erre összpontosít ez a fogalom;
- nincsenek névtelen függvények vagy lambdák, ezért minden átadott eljárást a szokásos módon kell megírni és elnevezni;
- egy eljárás nem adhat vissza egy másik eljárást, és a legközelebbi megfelelője egy eljárást tároló változónak az *eljárásmutató*, amelyre ez a tanterv nem tér ki.

Emiatt a Fortran eljárásargumentumai közelebb állnak a C nyelvbeli függvénymutatókhoz, mint a Python függvényeihez.

## Eljárás átadása

Nézzünk egy függvényt, amely egy másik, `f` függvényt alkalmaz egy tömb minden elemére, nagyjából úgy, ahogy a `map` a Pythonban és a JavaScriptben:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

Az `f` argumentumot egy `interface` blokk deklarálja.
A blokk megismétli egy függvény első sorát és deklarációit, a törzse nélkül: azt mondja meg, milyen függvénynek kell lennie `f`-nek, itt olyannak, amely egy `integer` értéket kap és egy `integer` értéket ad vissza.
Az `apply_to_all` belsejében ugyanúgy hívjuk `f`-et, mint bármely más függvényt.

A hívó a függvény nevét adja át zárójelek és argumentumok nélkül:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

A fordító ellenőrzi, hogy az átadott függvény illeszkedik-e az interfészhez: az argumentumait, azok típusait és intentjeit, valamint az eredmény típusát.
Az eltérés fordítási hiba, például `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

A szubrutinok is ugyanígy átadhatók, ha a `subroutine` szerepel az interfészblokkban.

## Absztrakt interfészek

Ha minden eljárásargumentumhoz külön kiírjuk az interfészblokkot, az hamar ismétlődő lesz.
Egy *absztrakt interfész*, amelyet egyszer deklarálunk a modulban a `contains` előtt, nevet ad az interfésznek:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

Az `int_function` és az `int_test` nem valódi függvények, hanem interfészek nevei.
Ezután egy `procedure` deklaráció ilyen interfésszel deklarál egy argumentumot:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

A `procedure(int_test) :: test` ugyanazt jelenti, mint egy interfészblokk a `test` számára, csak rövidebb, és minden olyan eljárás megoszthatja, amely egy tesztet kap.

## Példa: numerikus integrálás

Az eljárásargumentumok régi, gyakori mintát jelentenek a tudományos kódban, ahol gyakran olyan számításra van szükség, amely bármely függvénnyel működik.
A trapézszabály közelítőleg kiszámítja a görbe alatti területet úgy, hogy összeadja a vékony trapézok területét:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## Opcionális eljárásargumentumok

Egy eljárásargumentum lehet `optional`, ahogy az [Opcionális argumentumok fogalom][concept-optional-arguments] című fogalomban is látható, és a `present` megmondja, hogy átadták-e:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## Tiszta eljárásargumentumok

Egy tiszta eljárás, amiről az [Elemi eljárások fogalom][concept-elemental-procedures] című fogalom szól, csak tiszta eljárásokat hívhat, és ez az eljárásargumentumaira is vonatkozik.
Ezért az interfésznek `pure`-t kell tartalmaznia:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Ha egy tiszta eljárás argumentumát `procedure(int_function)` deklarációval adjuk meg, az fordítási hiba: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
Ha pedig olyan függvényt adunk át, amely nem tiszta, miközben az interfész `pure`-t ír elő, akkor az interfész nem illeszkedik.

## Mit lehet átadni

- Egy modul bármely eljárása, legyen az függvény vagy szubrutin, feltéve, hogy illeszkedik az interfészhez.
- Az általad írt elemi eljárás nem adható át: fordítási hiba lesz, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Helyette írj egy nem elemi függvényt, vagy egy tisztát.
- Csak bizonyos beépített függvények adhatók át, és azok is csak `intrinsic` deklaráció után, például `intrinsic :: dsqrt` a hívó eljárásban.
  Az átadott névnek *specifikus* névnek kell lennie, egyetlen típushoz: a `sqrt` az alapértelmezett `real` típusú értékek négyzetgyökét adja meg, ezért `double precision` esetén `dsqrt`, egy `integer` abszolút értékéhez pedig `iabs`.
  Sok beépített függvény, például a `max` és a `min`, egyáltalán nem adható át: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Általában egyszerűbb a beépített függvényt egy saját függvénybe csomagolni, és azt átadni.

### Belső eljárások

Egy eljárás tartalmazhat saját eljárásokat, egy `contains` utasítás és az eljárás saját `end` utasítása között.
Ezek a *belső eljárások* használhatják az őket tartalmazó eljárás változóit, és a Fortran 2008 óta argumentumként is átadhatók:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

A `times_factor` a `factor` nevű változót használja, amely a `scaled_sum` argumentuma; ez áll a legközelebb a closure fogalmához, amennyire a Fortran eljut.
A GFortran azonban apró kódrészekkel építi fel az ilyen hívásokat a veremen, és a linker figyelmeztet, hogy a program `requires executable stack`.
Egyes rendszerek megtagadják az ilyen programok futtatását, ezért óvatosan használd a belső eljárásokat argumentumként.

## További olvasmányok

- [Fortran-lang: Eljárások][ref-fortran-organising-code]
- [Intel Fortran: Absztrakt interfészek][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE` deklaráció][web-intel-procedure]
- [Wikipedia: Magasabb rendű függvény][wiki-higher-order-function]
- [Wikipedia: Trapézszabály][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
