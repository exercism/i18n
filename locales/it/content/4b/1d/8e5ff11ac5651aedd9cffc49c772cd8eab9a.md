# Informazioni

Una procedura può ricevere un'altra procedura come argomento e chiamarla.
In questo modo una sola procedura può svolgere un compito in molti modi: applicare una qualsiasi funzione a ogni elemento di un array, contare gli elementi che superano un qualsiasi test o trovare l'area sotto una qualsiasi curva.

Linguaggi come Python, JavaScript e Julia trattano le funzioni come valori, che possono essere memorizzati in variabili, restituiti da altre funzioni e scritti sul momento come funzioni anonime, o lambda.
Fortran è più limitato:

- una procedura può essere passata come argomento, ed è ciò di cui si occupa questo concetto;
- non esistono funzioni anonime né lambda, quindi ogni procedura che viene passata deve essere scritta e avere un nome, come al solito;
- una procedura non può restituire un'altra procedura, e la cosa più vicina a una variabile che contiene una procedura è un *puntatore a procedura*, che questo programma non tratta.

Questo rende gli argomenti di tipo procedura di Fortran più simili ai puntatori a funzione del C che alle funzioni di Python.

## Passare una procedura

Ecco una funzione che applica un'altra funzione, `f`, a ogni elemento di un array, più o meno come fa `map` in Python e JavaScript:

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

L'argomento `f` è dichiarato con un blocco `interface`.
Il blocco ripete la prima riga e le dichiarazioni di una funzione, senza il corpo: dice che tipo di funzione deve essere `f`, qui una che prende un `integer` e restituisce un `integer`.
All'interno di `apply_to_all`, `f` viene chiamata come qualsiasi altra funzione.

Chi chiama passa il nome di una funzione, senza parentesi né argomenti:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

Il compilatore controlla che la funzione passata corrisponda all'interfaccia: i suoi argomenti, i loro tipi e i loro intent, e il tipo del risultato.
Una mancata corrispondenza è un errore di compilazione, come `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Anche le subroutine possono essere passate allo stesso modo, con una `subroutine` nel blocco `interface`.

## Interfacce astratte

Scrivere il blocco `interface` per ogni argomento di tipo procedura diventa presto ripetitivo.
Un'*interfaccia astratta*, dichiarata una volta nel modulo prima di `contains`, dà un nome all'interfaccia:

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

I nomi `int_function` e `int_test` sono nomi di interfacce, non di funzioni reali.
Una dichiarazione `procedure` serve poi a dichiarare un argomento con quell'interfaccia:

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

`procedure(int_test) :: test` ha lo stesso significato di un blocco `interface` per `test`, ma è più corto, e ogni procedura che riceve un test può condividerlo.

## Un esempio: integrazione numerica

Gli argomenti di tipo procedura sono uno schema vecchio e comune nel codice scientifico, che spesso richiede un calcolo che funzioni per qualsiasi funzione.
La regola del trapezio trova l'area sotto una curva in modo approssimativo, sommando le aree di trapezi sottili:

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

## Argomenti di tipo procedura opzionali

Un argomento di tipo procedura può essere `optional`, come nel [concetto Argomenti opzionali][concept-optional-arguments], e `present` indica se è stato fornito:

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

## Argomenti di tipo procedura puri

Una procedura pura, dal [concetto Procedure elementali][concept-elemental-procedures], può chiamare solo procedure pure, e questo include i suoi argomenti di tipo procedura.
Quindi l'interfaccia deve indicare `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Una procedura pura con un argomento dichiarato come `procedure(int_function)` produce un errore di compilazione, `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
E passare una funzione che non è pura, dove l'interfaccia indica `pure`, è una mancata corrispondenza dell'interfaccia.

## Cosa si può passare

- Qualsiasi procedura in un modulo, che sia una funzione o una subroutine, purché corrisponda all'interfaccia.
- Una procedura elementale scritta da te non può essere passata: è un errore di compilazione, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Al suo posto, scrivi una funzione non elementale, o una funzione pura, da passare.
- Solo alcune funzioni intrinseche possono essere passate, e solo dopo una dichiarazione `intrinsic`, come `intrinsic :: dsqrt` nella procedura chiamante.
  Il nome passato deve essere un nome *specifico*, per un solo tipo: `sqrt` passa la radice quadrata di un `real` predefinito, quindi per `double precision` è `dsqrt`, e per il valore assoluto di un `integer` è `iabs`.
  Molte funzioni intrinseche, come `max` e `min`, non possono essere passate affatto: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Di solito è più semplice racchiudere la funzione intrinseca in una funzione scritta da te, e passare quella.

### Procedure interne

Una procedura può contenere procedure proprie, tra un'istruzione `contains` e l'istruzione `end` della procedura stessa.
Queste *procedure interne* possono usare le variabili della procedura che le contiene e, da Fortran 2008, possono essere passate come argomenti:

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

`times_factor` usa `factor`, un argomento di `scaled_sum`: è quanto di più vicino a una closure Fortran riesca a offrire.
Ma GFortran costruisce queste chiamate con piccoli pezzi di codice sullo stack, e il linker avverte che il programma `requires executable stack`.
Alcuni sistemi si rifiutano di eseguire programmi di questo tipo, quindi usa le procedure interne come argomenti con prudenza.

## Ulteriori letture

- [Fortran-lang: Procedure][ref-fortran-organising-code]
- [Intel Fortran: Interfacce astratte][web-intel-abstract-interface]
- [Intel Fortran: dichiarazione `PROCEDURE`][web-intel-procedure]
- [Wikipedia: funzione di ordine superiore][wiki-higher-order-function]
- [Wikipedia: regola del trapezio][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
