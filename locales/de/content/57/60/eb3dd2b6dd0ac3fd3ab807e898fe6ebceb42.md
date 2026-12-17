# Einführung

## Fehler

Fortran kennt keine Exceptions: Es gibt kein `try` und kein `catch` wie in Python, Java und JavaScript.
Stattdessen meldet eine Prozedur, die fehlschlagen kann, über ein Argument, einen *Status*, was passiert ist, und der Aufrufer prüft ihn nach dem Aufruf.

### Status-Argumente

Ein Status ist üblicherweise ein Argument mit dem Typ `integer, intent(out)` einer Subroutine.
Nach Konvention bedeutet `0`, dass alles gut gegangen ist, und jeder andere Wert steht für eine Art des Fehlschlags.

Benannte Konstanten, die wie im [Konzept Basics][concept-basics] mit `parameter` deklariert werden, geben jedem Wert einen Namen, sodass weder die Prozedur noch ihre Aufrufer sich die Zahlen merken müssen:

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

- Setze den Status auf jedem Pfad durch die Prozedur, auch auf dem erfolgreichen Weg.
- Wenn die Prozedur fehlschlägt, lass ihre anderen Ergebnisse unverändert, so wie `withdraw` `balance` nicht anfasst.

Der Aufrufer prüft den Status nach dem Aufruf und entscheidet, was zu tun ist:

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

Nichts zwingt den Aufrufer, den Status anzusehen, also denk daran, ihn zu prüfen.

### Meldungen

Ein Status passt gut zu einem Programm, das entscheiden muss, was zu tun ist, aber ein Mensch braucht Worte.
Eine Funktion kann einen Status mit einem `select case`-Konstrukt aus dem [Konzept Select Case][concept-select-case] und einem `character(len=:), allocatable`-Ergebnis aus dem [Konzept Strings][concept-strings] in eine Meldung umwandeln:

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

Eine Subroutine kann eine Meldung durch ein Argument mit dem Typ `character(len=:), allocatable, intent(out)` zurückgeben.
Ein solches Argument hat zu Beginn der Subroutine keinen Wert, also gib ihm einen, etwa `""`, bevor du es liest oder etwas hinzufügst.

### Fehler beim `read`

Ein `read` aus einem String aus dem [Konzept String Formatting][concept-string-formatting] bricht das Programm ab, wenn der Text keine Zahl ist.
Mit `iostat=` meldet es stattdessen einen Status, der `0` ist, wenn alles gut gegangen ist:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Das Programm beenden

`error stop` beendet das ganze Programm sofort und meldet einen Fehler:

```fortran
error stop "the account file is missing"
```

Verwende es nur für Fehler, von denen sich das Programm nicht erholen kann.
Eine Prozedur, die andere aufrufen, sollte stattdessen einen Status melden und den Aufrufer entscheiden lassen.

In diesem Track beendet `error stop` den Testlauf, sodass keine späteren Tests mehr laufen; die Tests erwarten es nie.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
