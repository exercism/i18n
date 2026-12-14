# Bevezetés

Egy új származtatott típus *kiterjeszthet* egy meglévőt: a meglévő típus összes komponensével és típushoz kötött eljárásával indul, és további saját elemeket is hozzáadhat.
Ezt nevezi a Python, a Java és a C++ öröklődésnek.

## Típus kiterjesztése

Az `extends` attribútum nevezi meg a kiterjesztendő típust, a *szülőtípust*:

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

A `bird`-nek két komponense van, a `name` az `animal`-ből és a saját `can_fly`-ja, valamint megvan az `animal` kötése is:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Az `animal`-hez kötött eljárás egy `class(animal)`-ként deklarált átadott objektumot fogad.
Ahogy a [típushoz kötött eljárások fogalma][concept-type-bound-procedures] is mondja, a `class` az `animal`-re épülő típusokat is elfogadja, így ugyanaz a `describe` működik egy `bird` esetében is.

Egy kiterjesztett típus saját kötéseket is hozzáadhat, például a `bird`-ben a `procedure :: fly`-t.
Ekkor már csak a `bird` és az őt kiterjesztő típusok rendelkeznek `fly`-jal.

## Kötés felülbírálása

Egy kiterjesztett típus sajátjával helyettesíthet egy örökölt eljárást úgy, hogy ugyanazon a néven egy új eljárást köt hozzá:

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

Az új eljárásnak ugyanazokat az argumentumokat kell fogadnia, mint a felülbírált eljárásnak, ugyanazokkal a nevekkel, típusokkal és intenttel, és ugyanolyan típusú eredményt kell visszaadnia.
Csak az átadott objektum változik, `class(animal)`-ről `class(bird)`-re, hogy az új eljárás használhassa a `bird` által hozzáadott komponenseket.

Mostantól `polly%describe()` a `"Polly is a bird that flies"` értéket adja, bármely más állat leírása viszont továbbra is `"... is an animal"`.

## Polimorfizmus

Egy `class(animal)`-ként deklarált formális argumentum elfogad egy `animal`-t vagy bármilyen típust, amely kiterjeszti azt.
Amikor egy eljárás egy kötést hív meg egy ilyen argumentumon, a tényleges argumentum saját típusának kötése fut le:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Ha adott a `polly` madár és egy Rex nevű `animal`, az `introduce(polly, rex)` az elsőnél a `bird_describe`-ot, a másodiknál a `describe`-ot hívja meg:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Ugyanaz a kód különböző típusokon másképp működik: ezt nevezik *polimorfizmusnak*.

## Absztrakt típusok és halasztott kötések

Előfordul, hogy a szülőtípus csak egy sablon, és minden állatnak egy konkrét állatfajtának kell lennie, a saját hangjával.
Egy `abstract` típusnak nem lehetnek saját értékei: ekkor a `type(animal) :: a` fordítási hiba.
Deklarálhat egy `deferred` kötést, amelyhez nem tartozik eljárás, csak egy *interfész*: azok az argumentumok és az az eredmény, amilyenekkel minden kiterjesztés eljárásának rendelkeznie kell.

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

Az `abstract interface` blokk magát az eljárást írja le, törzs nélkül.
Ez nevezi meg az interfészt, itt a `sound_interface`-t, amelyre a kötés `procedure(...)` része hivatkozik.
Az `import :: animal` sor teszi lehetővé, hogy az interfész használhassa az `animal` típust, amely a blokkon kívül van definiálva.

Ekkor minden típusnak, amely kiterjeszti az `animal`-t, felül kell bírálnia a `sound`-ot, különben fordítási hiba lép fel:

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
