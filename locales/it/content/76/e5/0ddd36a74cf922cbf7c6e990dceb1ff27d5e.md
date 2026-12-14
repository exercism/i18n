# Introduzione

Un nuovo tipo derivato può *estendere* un tipo esistente: parte con tutti i componenti e le procedure legate al tipo di quello esistente e può aggiungerne di propri.
Questo è ciò che Python, Java e C++ chiamano ereditarietà.

## Estendere un tipo

L'attributo `extends` indica il tipo da estendere, il *tipo genitore*:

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

Un `bird` ha due componenti, `name` da `animal` e il proprio `can_fly`, e il binding di `animal`:

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Una procedura legata ad `animal` riceve un oggetto passato dichiarato `class(animal)`.
Come dice il [concetto di procedure legate al tipo][concept-type-bound-procedures], `class` accetta anche i tipi costruiti su `animal`, quindi la stessa `describe` funziona per un `bird`.

Un tipo esteso può anche aggiungere binding propri, come `procedure :: fly` in `bird`.
Solo un `bird`, e i tipi che lo estendono, hanno allora `fly`.

## Sovrascrivere un binding

Un tipo esteso può sostituire una procedura ereditata con una propria, legando una nuova procedura con lo stesso nome:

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

La nuova procedura deve ricevere gli stessi argomenti di quella che sovrascrive, con gli stessi nomi, tipi e intent, e restituire lo stesso tipo di risultato.
Cambia solo l'oggetto passato, da `class(animal)` a `class(bird)`, così che la nuova procedura possa usare i componenti che `bird` aggiunge.

Ora `polly%describe()` vale `"Polly is a bird that flies"`, mentre qualsiasi altro animale viene ancora descritto come `"... is an animal"`.

## Polimorfismo

Un argomento fittizio dichiarato `class(animal)` accetta un `animal` o qualsiasi tipo che lo estende.
Quando una procedura chiama un binding su un argomento di questo tipo, viene eseguito il binding del tipo dell'argomento effettivo:

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Dati l'uccello `polly` e un `animal` chiamato Rex, `introduce(polly, rex)` chiama `bird_describe` per il primo e `describe` per il secondo:

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Lo stesso codice si comporta in modo diverso per tipi diversi: questo si chiama *polimorfismo*.

## Tipi astratti e binding differiti

A volte il tipo genitore è solo un modello, e ogni animale dovrebbe essere un tipo specifico di animale, ognuno con il proprio verso.
Un tipo `abstract` non può avere valori propri: `type(animal) :: a` è quindi un errore di compilazione.
Può dichiarare un binding `deferred`, che non ha una procedura, ma solo un'*interfaccia*: gli argomenti e il risultato che deve avere la procedura di ogni tipo che lo estende.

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

Il blocco `abstract interface` descrive la procedura, senza un corpo.
Dà un nome all'interfaccia, qui `sound_interface`, a cui fa riferimento il `procedure(...)` del binding.
La riga `import :: animal` permette all'interfaccia di usare il tipo `animal`, definito fuori dal blocco.

Ogni tipo che estende `animal` deve quindi sovrascrivere `sound`, altrimenti si ottiene un errore di compilazione:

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
