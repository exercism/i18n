# Introduzione

## Select case

### Il costrutto `select case`

Quando un valore va confrontato con diverse costanti, un costrutto `select case` è spesso più chiaro di una catena di blocchi `else if`, come visto nel [concetto Condizionali][concept-conditionals]:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

Il valore dopo `select case` è il *selettore*.
Fortran esegue il blocco del `case` i cui valori corrispondono, poi prosegue dopo `end select`.

- Un `case` può elencare diversi valori, separati da virgole.
- `case default` viene eseguito quando nessun altro `case` corrisponde.
  Senza di esso, se non corrisponde nulla, non viene eseguito nulla.
- A differenza dello `switch` di C e JavaScript e dello `switch` tradizionale di Java, un blocco non prosegue mai in quello successivo, quindi non c'è `break`.
- Nessun valore può comparire in più di un `case`: il compilatore segnala un errore.

### Intervalli

Un `case` può corrispondere a un intervallo di valori, scritto con i due punti, con entrambi gli estremi inclusi.
Si può omettere uno dei due estremi:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### Stringhe

Il selettore deve essere un `integer`, un `character` o un `logical`, non un numero in virgola mobile.
Un selettore di stringa viene confrontato con ciascun valore come lo confronterebbe `==`, come visto nel [concetto Stringhe][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

I valori in ogni `case` devono essere costanti, come i valori letterali: una variabile non è ammessa.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
