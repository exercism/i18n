# Introduzione

Un tipo derivato, del [concetto dei tipi derivati][concept-derived-types], può contenere sia procedure che dati.
Una procedura che appartiene a un tipo si chiama *procedura legata al tipo*, proprio come un metodo in Python, Java o C++.

## Legare una procedura a un tipo

Il tipo elenca le sue procedure dopo una riga `contains`, all'interno della definizione del tipo.
Le procedure stesse si scrivono come al solito, dopo il `contains` del modulo:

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

Ogni riga `procedure` è un *binding*.
`procedure :: increment` lega la subroutine `increment` con il suo stesso nome.
`procedure :: total => counter_total` lega la funzione `counter_total` con il nome `total`.

## L'oggetto passato: `class`

Il primo argomento di ogni procedura legata è il valore su cui la procedura viene chiamata, l'*oggetto passato*.
Viene dichiarato con `class(counter)`, non con `type(counter)`: usare `type` è un errore di compilazione.
`class` accetta anche tipi costruiti sopra `counter`, cosa che questo concetto non affronta; per ora usa sempre `class` per l'oggetto passato.

Il nome `self` è solo una convenzione, come in Python; anche `this`, come in Java e C++, è molto diffuso.
Una subroutine che modifica l'oggetto lo dichiara `intent(inout)`, mentre una che lo legge soltanto lo dichiara `intent(in)`.

## Chiamare una procedura legata al tipo

Una procedura legata al tipo si chiama con `%`, come un componente.
L'oggetto passato non compare nell'elenco degli argomenti: è il valore prima del `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Una funzione ha bisogno delle sue parentesi, anche quando non ha argomenti: `c%total` è un errore di compilazione.

Gli altri argomenti seguono tra le parentesi, come al solito.
Con un binding `procedure :: add` per questa subroutine:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` aggiunge 5 a `c%count`.

Un argomento può anche essere un altro valore dello stesso tipo, dichiarato con `class(counter)` o `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Con un binding `procedure :: same_count`, `a%same_count(b)` confronta `a` con `b`.

## Componenti private

Un componente dichiarato `private` può essere usato solo dal codice nel modulo del tipo:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Fuori dal modulo, `c%count` ora è un errore di compilazione, quindi l'unico modo per cambiare il conteggio è passare da `increment` e `add`, e l'unico modo per leggerlo è `total`.
Questo permette alle procedure del modulo di decidere come il conteggio può cambiare: `add`, per esempio, potrebbe ignorare un numero negativo.

Fuori dal modulo, a un costruttore di struttura non si può passare un valore per un componente privato.
Per questo un modulo di solito fornisce una funzione che costruisce un nuovo valore.
È una normale funzione del modulo, non un binding, dato che non c'è ancora un valore su cui chiamarla:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
