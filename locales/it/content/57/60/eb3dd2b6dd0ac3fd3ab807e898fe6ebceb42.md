# Introduzione

## Errori

Fortran non ha eccezioni: non ci sono `try` e `catch`, come in Python, Java e JavaScript.
Una procedura che può fallire riporta invece cosa è successo tramite un argomento, uno *stato*, e il chiamante lo controlla dopo la chiamata.

### Argomenti di stato

Uno stato è di solito un argomento `integer, intent(out)` di una subroutine.
Per convenzione, `0` significa che è andato tutto bene, e ogni altro valore rappresenta un tipo di errore.

Le costanti con nome, dichiarate con `parameter` come nel [concetto Nozioni di base][concept-basics], danno un nome a ciascun valore, così né la procedura né i suoi chiamanti devono ricordare i numeri:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- Imposta lo stato su ogni percorso attraverso la procedura, incluso quello riuscito.
- Quando la procedura fallisce, lascia invariati gli altri risultati, come `withdraw` lascia `balance` com'è.

Il chiamante controlla lo stato dopo la chiamata e decide cosa fare:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

Niente obbliga il chiamante a controllare lo stato: ricordati di farlo.

### Messaggi

Uno stato va bene per un programma, che deve decidere cosa fare, ma una persona ha bisogno di parole.
Una funzione può trasformare uno stato in un messaggio, con un costrutto `select case`, dal [concetto Select Case][concept-select-case], e un risultato `character(len=:), allocatable`, dal [concetto Stringhe][concept-strings]:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

Una subroutine può restituire un messaggio tramite un argomento `character(len=:), allocatable, intent(out)`.
Un argomento del genere non ha un valore quando la subroutine inizia, quindi assegnagli un valore, come `""`, prima di leggerlo o di aggiungervi qualcosa.

### Errori da `read`

Una `read` da una stringa, dal [concetto Formattazione delle stringhe][concept-string-formatting], ferma il programma se il testo non è un numero.
Con `iostat=`, riporta invece uno stato, che è `0` se è andato tutto bene:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Interrompere il programma

`error stop` termina tutto il programma all'istante e segnala un errore:

```fortran
error stop "the account file is missing"
```

Usalo solo per errori da cui il programma non può riprendersi.
Una procedura chiamata da altri dovrebbe invece riportare uno stato e lasciare che decida il chiamante.

In questa traccia, `error stop` termina l'esecuzione dei test, quindi nessun test successivo viene eseguito; i test non se lo aspettano mai.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
