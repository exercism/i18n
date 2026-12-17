# Introduzione

## Condizionali

### Operatori di confronto

Fortran dispone di sei operatori di confronto, che confrontano due numeri e restituiscono un risultato `logical`, come nel [concetto Booleani][concept-booleans]:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

«Diverso da» si scrive `/=` e non `!=`, come invece accade in molti altri linguaggi: in Fortran, `!` apre un commento.

Quando un confronto mescola un `integer` con un `double precision`, l'`integer` viene convertito per primo, come avviene nell'aritmetica del [concetto Numeri][concept-numbers].

I risultati dei calcoli in `double precision` sono raramente esatti: non confrontarli con `==`. Verifica invece che la loro differenza sia minore di un numero piccolo, chiamato *tolleranza*, ad esempio `1.0d-9`, che corrisponde a 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

I confronti vengono applicati dopo l'aritmetica e prima degli operatori logici, come `.and.` e `.or.`, quindi non servono parentesi:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

I confronti non si possono concatenare: `1 <= n <= 5` è un errore di compilazione, che in un `if` si manifesta solo come `Syntax error in IF-expression`. Scrivi invece `1 <= n .and. n <= 5`.

### Il costrutto `if`

Il costrutto `if` esegue un blocco di istruzioni solo quando una condizione è vera. La condizione è sempre tra parentesi ed è seguita da `then`. Deve essere di tipo `logical`: `if (n)`, dove `n` è un `integer`, è un errore di compilazione.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

I blocchi `else if` verificano altre condizioni, mentre un blocco `else` viene eseguito quando nessuna di esse è vera. Fortran valuta le condizioni dall'alto verso il basso ed esegue solo il blocco della prima che risulta vera.

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

In una funzione, assicurati che ogni percorso imposti il risultato. Altrimenti, la funzione potrebbe restituire un valore privo di significato.

### L'istruzione `if`

Per una singola istruzione esiste una forma su una sola riga, senza `then` né `end if`:

```fortran
if (n < 0) n = 0
```

Non può avere un `else`.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
