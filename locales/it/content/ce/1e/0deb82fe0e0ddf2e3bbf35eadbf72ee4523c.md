# Introduzione

## Stringhe

### Il tipo `character`

Il tipo stringa di Fortran si chiama `character`.
Un letterale stringa si scrive tra virgolette doppie o singole:

```fortran
"Hello"
'Hello'
```

Ogni valore `character` ha una *lunghezza*, che fa parte del suo tipo.
Una variabile dichiarata con `character(len=n)` contiene sempre esattamente `n` caratteri.
Un valore più corto viene riempito con spazi alla fine, mentre uno più lungo viene troncato:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Senza una lunghezza, come in `character :: initial`, la lunghezza è 1.

Una costante può prendere la lunghezza dal proprio valore, con `len=*`:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

In questo percorso, i risultati che sono stringhe vengono mostrati tra virgolette doppie, così da poter vedere gli spazi agli estremi.

### Le stringhe come argomenti e valori restituiti

Una funzione che riceve una stringa la dichiara con `len=*`, così da accettare una stringa di qualsiasi lunghezza.

Una variabile dichiarata con `character(len=:), allocatable` ha una *lunghezza differita*: prende la lunghezza di qualunque cosa le venga assegnata.
Una funzione che restituisce una stringa di solito dichiara così il proprio risultato, in modo che sia lungo esattamente quanto serve.
Una funzione di questo tipo ha bisogno della clausola `result`, che dà al risultato un nome proprio, così che possa essere dichiarato come qualsiasi altra variabile.
In questo esempio il risultato si chiama `greeting` e la funzione lo imposta assegnando a `greeting`, non a `greet`:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Lunghezza e spazi

| Funzione      | Risultato                                           |
| ------------- | -------------------------------------------------- |
| `len(s)`      | la lunghezza di `s`, compresi gli spazi finali      |
| `trim(s)`     | `s` senza gli spazi finali                          |
| `adjustl(s)`  | `s` con gli spazi iniziali spostati alla fine       |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` conserva la lunghezza della stringa, quindi `trim(adjustl(s))` rimuove gli spazi a entrambe le estremità.

### Unire le stringhe

L'operatore `//` unisce due stringhe.
La lunghezza del risultato è la somma delle loro lunghezze, quindi gli spazi finali della prima stringa restano in mezzo:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Sottostringhe

`s(i:j)` è la parte di `s` dalla posizione `i` alla posizione `j`, estremi inclusi.
Le posizioni partono da 1 e si può omettere una delle due estremità:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Se `j` è minore di `i`, la sottostringa è vuota.
Altrimenti, entrambe le posizioni devono essere comprese nella stringa: di solito il compilatore non può verificarle ed una posizione sbagliata dà un risultato sbagliato, o un crash.

### Ricerca

`index(s, sub)` dà la posizione in cui `sub` compare per la prima volta in `s`, oppure `0` se non compare:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Confrontare le stringhe

`==` e `/=` confrontano le stringhe.
Prima di confrontare due stringhe di lunghezza diversa, Fortran riempie quella più corta con spazi, quindi gli spazi finali non fanno alcuna differenza:

```fortran
"abc" == "abc   "   ! => .true.
```
