# Introduzione

L'algebra lineare è la matematica dei vettori e delle matrici, e Fortran ha funzioni integrate per le sue operazioni più comuni.

## Vettori

Un vettore, come un punto o una direzione nel piano, è un array a una dimensione, di solito di `double precision`.
Sommare vettori, o moltiplicarne uno per un numero, funziona elemento per elemento, come nel [concetto Operazioni sugli array][concept-array-operations]:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` e `norm2`

`dot_product` moltiplica elemento per elemento due vettori della stessa dimensione e somma i risultati:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

Il prodotto scalare di due vettori di lunghezza 1 vale 1 quando puntano nella stessa direzione, 0 quando sono perpendicolari e -1 quando puntano in direzioni opposte.

`norm2` dà la lunghezza di un vettore, cioè la radice quadrata della somma dei quadrati dei suoi elementi.
Dividere un vettore per la sua lunghezza dà un vettore di lunghezza 1 che punta nella stessa direzione: l'operazione si chiama *normalizzazione* del vettore.

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

Come `sum`, `norm2` accetta un argomento `dim`, quindi `norm2(m, dim=1)` dà la lunghezza di ogni colonna di una matrice `m`.

## Moltiplicazione tra matrici: `matmul`

`a * b` moltiplica due matrici elemento per elemento, ma non è il prodotto tra matrici.
`matmul(a, b)` fa questo: ogni elemento del risultato è il prodotto scalare di una riga di `a` e di una colonna di `b`.
Quindi il numero di colonne di `a` deve essere uguale al numero di righe di `b`, e il risultato ha le righe di `a` e le colonne di `b`:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

La `&` alla fine di una riga continua l'istruzione sulla riga successiva.

`matmul` moltiplica anche una matrice per un vettore, che tratta come una colonna:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Rotazione

Moltiplicare per una *matrice di rotazione* fa ruotare i vettori del piano attorno all'origine.
Questa matrice li ruota in senso antiorario di un angolo θ:

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` e `cos` prendono l'angolo in *radianti*: un giro completo è 2π radianti, e un angolo retto è π/2.
Fortran non ha una costante per π, ma `acos`, l'arcocoseno, la fornisce, dato che l'angolo il cui coseno è -1 è π.
Una costante `parameter` può essere calcolata da una funzione integrata di questo tipo:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Confrontare i risultati

Come spiega il [concetto Numeri][concept-numbers], i risultati dei calcoli con `double precision` sono raramente esatti, come mostra `cos(pi / 2)`.
Quindi confrontali con una tolleranza, invece che con `==`:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
