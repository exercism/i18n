# Introduzione

## Maschere di array

Una *maschera* è un array `logical` che seleziona alcuni elementi di un altro array, gli elementi in cui la maschera vale `.true.`.
Un confronto su un intero array produce una maschera, come nel [concetto Operazioni sugli array][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Molte funzioni intrinseche, come `mod`, funzionano anche su ogni elemento di un array, e `.and.`, `.or.` e `.not.` combinano le maschere elemento per elemento:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### L'argomento `mask`

Le riduzioni come `sum`, `product`, `maxval` e `minval` accettano un argomento facoltativo `mask`, che fa loro usare solo gli elementi in cui la maschera è `.true.`.
Si scrive con il nome, `mask=`, come `dim=` per `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Selezione di elementi: `pack`

`pack(array, mask)` restituisce un nuovo array con gli elementi in cui la maschera è `.true.`, nel loro ordine originale:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

La dimensione del risultato è il numero di elementi `.true.` nella maschera, che `count` restituisce.

### Scegliere elemento per elemento: `merge` e `where`

`merge(tsource, fsource, mask)` sceglie, per ogni elemento, l'elemento di `tsource` dove la maschera è `.true.` e l'elemento di `fsource` dove è `.false.`.
Un singolo valore vale come quel valore in ogni elemento:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

L'istruzione `where` fa lo stesso lavoro modificando un array: assegna solo agli elementi in cui la maschera è `.true.` e lascia stare gli altri.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Ricerca: `findloc`

`findloc(array, value, dim=1)` restituisce la posizione del primo elemento uguale a `value`, oppure `0` se non ce n'è nessuno.
Come con `maxloc`, `dim=1` fa sì che restituisca un singolo `integer`:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Cercare `.true.` in una maschera trova il primo elemento che soddisfa una condizione:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
