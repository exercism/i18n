# Introduzione

Fortran è stato il primo linguaggio di programmazione ad alto livello ampiamente utilizzato.
È apparso per la prima volta nel 1957 ed è tuttora sviluppato e ampiamente utilizzato, soprattutto per il calcolo scientifico.

Questa track usa una forma moderna del linguaggio, lo standard Fortran 2008.
Il codice viene compilato e testato con il compilatore GNU Fortran, GFortran.

## Moduli

In questa track, ogni soluzione è un *modulo*, un contenitore con un nome che raccoglie costanti e funzioni.
I test sono in un programma separato, che usa il modulo.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` dice al compilatore di segnalare un errore se dimentichi di dichiarare un nome.
  Includilo sempre.
- `contains` separa le dichiarazioni dalle funzioni.
- `!` apre un commento, che arriva fino alla fine della riga.
  In questo programma, `! =>` in un esempio di codice mostra il valore di un'espressione.

I file dell'esercizio contengono già questa struttura.

## Dichiarazioni

Fortran è tipizzato staticamente: ogni variabile ha un tipo fisso, che *dichiari* prima di usarla.
Questo concetto usa un solo tipo, `integer`, per i numeri interi.

```fortran
integer :: width
```

L'attributo `parameter` dichiara una costante.
Le si deve assegnare un valore, che non può mai cambiare:

```fortran
integer, parameter :: sides = 4
```

## Aritmetica

`+`, `-` e `*` sommano, sottraggono e moltiplicano, e le parentesi raggruppano come ti aspetti.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Funzioni

Ecco un modulo con una costante e due funzioni.
La prima calcola il perimetro di un quadrato, la seconda quello di una cornice posta all'esterno del quadrato, con uno spazio su ogni lato:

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

Chiamando le funzioni si ottengono questi risultati:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- La prima riga indica il tipo del risultato, poi il nome della funzione e i suoi argomenti.
- Tutte le dichiarazioni vengono all'inizio, prima di qualsiasi altra istruzione.
- Anche ogni argomento va dichiarato.
  `intent(in)` dice che la funzione lo legge soltanto.
- Una funzione può dichiarare variabili proprie, come `outer_length`, per i valori che le servono man mano.
- Per impostare il risultato, assegna un valore al nome stesso della funzione.
  Non puoi scrivere `return` con un valore, come faresti in Python, Java o JavaScript.
- Le funzioni possono usare le costanti del modulo e possono chiamarsi l'una con l'altra in qualsiasi ordine.

Per convenzione, i nomi sono parole minuscole separate da underscore, come `frame_length`.
