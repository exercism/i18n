# Bevezetés

## Hibák

A Fortranban nincsenek kivételek: nincs `try` és `catch`, mint a Pythonban, a Java-ban és a JavaScriptben.
Ehelyett egy eljárás, amely hibázhat, egy argumentumon, egy *státuszon* keresztül jelenti, mi történt, és a hívó a hívás után ellenőrzi azt.

### Státuszargumentumok

A státusz általában egy szubrutin `integer, intent(out)` argumentuma.
Megállapodás szerint a `0` azt jelenti, hogy minden rendben ment, a többi érték pedig egy-egy hibatípusra utal.

A `parameter` kulcsszóval deklarált nevesített konstansok nevet adnak minden értéknek, ahogy az [Alapok][concept-basics] fogalomban is, így sem az eljárásnak, sem a hívóinak nem kell megjegyezniük a számokat:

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

- Az eljárás minden lefutási útvonalán állítsd be a státuszt, a sikeresen is.
- Ha az eljárás hibázik, hagyd változatlanul a többi eredményét, ahogy a `withdraw` is érintetlenül hagyja a `balance` értékét.

A hívó a hívás után ellenőrzi a státuszt, és eldönti, mit tegyen:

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

Semmi sem kényszeríti a hívót, hogy megnézze a státuszt, ezért ne felejtsd el ellenőrizni.

### Üzenetek

A státusz a programnak való, amelynek el kell döntenie, mit tegyen, az embernek viszont szavakra van szüksége.
Egy függvény üzenetté alakíthatja a státuszt egy `select case` szerkezettel, amely a [Select Case][concept-select-case] fogalomból származik, és egy `character(len=:), allocatable` eredménnyel, amely a [Stringek][concept-strings] fogalomból:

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

Egy szubrutin egy `character(len=:), allocatable, intent(out)` argumentumon keresztül is visszaadhat üzenetet.
Egy ilyen argumentumnak a szubrutin indulásakor nincs értéke, ezért adj neki egyet, például `""`, mielőtt olvasnád vagy bővítenéd.

### Hibák a `read` használatakor

A stringből olvasó `read`, amely a [String formázás][concept-string-formatting] fogalomból ismert, leállítja a programot, ha a szöveg nem szám.
Az `iostat=` megadásával viszont státuszt jelent, amely `0`, ha minden rendben ment:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### A program leállítása

Az `error stop` azonnal véget vet az egész programnak, és hibát jelez:

```fortran
error stop "the account file is missing"
```

Csak olyan hibákra használd, amelyekből a program nem tud felépülni.
Egy olyan eljárás, amelyet mások hívnak, inkább státuszt jelentsen, és hagyja, hogy a hívó döntsön.

Ezen a kurzuson az `error stop` leállítja a tesztfutást, így a későbbi tesztek sem futnak le; a tesztek soha nem számítanak rá.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
