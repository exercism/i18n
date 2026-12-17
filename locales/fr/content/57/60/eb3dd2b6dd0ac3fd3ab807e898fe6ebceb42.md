# Introduction

## Erreurs

Fortran ne connaît pas les exceptions : il n'y a pas de `try` ni de `catch`, comme en Python, en Java ou en JavaScript. À la place, une procédure qui peut échouer signale ce qui s'est passé par un argument, un *statut*, et l'appelant le vérifie après l'appel.

### Arguments de statut

Un statut est généralement un argument `integer, intent(out)` d'un sous-programme. Par convention, `0` signifie que tout s'est bien passé, et chaque autre valeur correspond à un type d'échec.

Des constantes nommées, déclarées avec `parameter` comme dans le [concept des bases][concept-basics], donnent un nom à chaque valeur, pour que ni la procédure ni ses appelants n'aient à retenir les nombres :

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

- Définis le statut sur tous les chemins de la procédure, y compris celui qui réussit.
- Quand la procédure échoue, laisse ses autres résultats inchangés, comme `withdraw` laisse `balance` intact.

L'appelant vérifie le statut après l'appel et décide de ce qu'il doit faire :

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

Rien n'oblige l'appelant à regarder le statut, alors pense bien à le vérifier.

### Messages

Un statut convient à un programme, qui doit décider quoi faire, mais une personne a besoin de mots. Une fonction peut transformer un statut en message, grâce à une construction `select case`, du [concept Select Case][concept-select-case], et à un résultat `character(len=:), allocatable`, du [concept des _strings_][concept-strings] :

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

Un sous-programme peut renvoyer un message par un argument `character(len=:), allocatable, intent(out)`. Un tel argument n'a pas de valeur au début du sous-programme : donne-lui-en une, comme `""`, avant de le lire ou d'y ajouter quelque chose.

### Erreurs avec `read`

Une lecture avec `read` depuis une _string_, du [concept de formatage des _strings_][concept-string-formatting], arrête le programme si le texte n'est pas un nombre. Avec `iostat=`, elle signale un statut à la place, qui vaut `0` si tout s'est bien passé :

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Arrête le programme

`error stop` met fin à tout le programme d'un coup et signale une erreur :

```fortran
error stop "the account file is missing"
```

Utilise-le uniquement pour des erreurs dont le programme ne peut pas se remettre. Une procédure que d'autres appellent devrait plutôt signaler un statut et laisser l'appelant décider.

Dans ce parcours, `error stop` met fin à l'exécution des tests, donc aucun test suivant ne s'exécute ; les tests ne s'y attendent jamais.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
