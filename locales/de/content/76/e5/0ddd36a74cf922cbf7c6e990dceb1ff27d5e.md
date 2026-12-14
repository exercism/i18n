# Einführung

Ein neuer abgeleiteter Typ kann einen bestehenden *erweitern*: Er beginnt mit allen Komponenten und typgebundenen Prozeduren des bestehenden Typs und kann eigene hinzufügen.
Das ist das, was Python, Java und C++ Vererbung nennen.

## Einen Typ erweitern

Das Attribut `extends` benennt den Typ, der erweitert wird, den *Elterntyp*:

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

Ein `bird` hat zwei Komponenten, `name` aus `animal` und sein eigenes `can_fly`, und dazu die Bindung von `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Eine an `animal` gebundene Prozedur nimmt ein übergebenes Objekt entgegen, das als `class(animal)` deklariert ist.
Wie das [Konzept der typgebundenen Prozeduren][concept-type-bound-procedures] erklärt, akzeptiert `class` auch die Typen, die auf `animal` aufbauen. Deshalb funktioniert dasselbe `describe` auch für einen `bird`.

Ein erweiterter Typ kann auch eigene Bindungen hinzufügen, etwa `procedure :: fly` in `bird`.
Dann haben nur ein `bird` und die Typen, die ihn erweitern, `fly`.

## Eine Bindung überschreiben

Ein erweiterter Typ kann eine geerbte Prozedur durch eine eigene ersetzen, indem er eine neue Prozedur unter demselben Namen bindet:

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

Die neue Prozedur muss dieselben Argumente annehmen wie die, die sie überschreibt, mit denselben Namen, Typen und Intent-Angaben, und denselben Ergebnistyp zurückgeben.
Nur das übergebene Objekt ändert sich, von `class(animal)` zu `class(bird)`, damit die neue Prozedur die Komponenten nutzen kann, die `bird` hinzufügt.

Jetzt liefert `polly%describe()` den Wert `"Polly is a bird that flies"`, während jedes andere Tier weiterhin als `"... is an animal"` beschrieben wird.

## Polymorphismus

Ein Dummy-Argument, das als `class(animal)` deklariert ist, akzeptiert ein `animal` oder jeden Typ, der es erweitert.
Ruft eine Prozedur eine Bindung an einem solchen Argument auf, läuft die Bindung des Typs, den das tatsächliche Argument wirklich hat:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Mit dem Vogel `polly` und einem `animal` namens Rex ruft `introduce(polly, rex)` für das erste Argument `bird_describe` auf und für das zweite `describe`:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Derselbe Code arbeitet für verschiedene Typen unterschiedlich: Das nennt man *Polymorphismus*.

## Abstrakte Typen und deferred-Bindungen

Manchmal ist der Elterntyp nur eine Vorlage, und jedes Tier soll eine bestimmte Art von Tier sein, jedes mit seinem eigenen Laut.
Ein `abstract`-Typ kann keine eigenen Werte haben: `type(animal) :: a` ist dann ein Compilerfehler.
Er kann eine `deferred`-Bindung deklarieren. Sie hat keine Prozedur, nur ein *Interface*: die Argumente und das Ergebnis, die die Prozedur jeder Erweiterung haben muss.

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

Der `abstract interface`-Block beschreibt die Prozedur, ohne einen Rumpf.
Er gibt dem Interface einen Namen, hier `sound_interface`, auf den sich das `procedure(...)` der Bindung bezieht.
Die Zeile `import :: animal` erlaubt dem Interface, den Typ `animal` zu verwenden, der außerhalb des Blocks definiert ist.

Jeder Typ, der `animal` erweitert, muss dann `sound` überschreiben, sonst ist es ein Compilerfehler:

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
