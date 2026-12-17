# Introducción

## Errores

Fortran no tiene excepciones: no hay `try` ni `catch`, como en Python, Java y JavaScript.
En su lugar, un procedimiento que puede fallar informa lo que ocurrió mediante un argumento, un *estado*, y quien hace la llamada lo comprueba después de la llamada.

### Argumentos de estado

Un estado suele ser un argumento `integer, intent(out)` de una subrutina.
Por convención, `0` significa que todo salió bien, y cada otro valor representa un tipo de fallo.

Las constantes con nombre, declaradas con `parameter` como en el [concepto de fundamentos][concept-basics], le dan un nombre a cada valor, de modo que ni el procedimiento ni quienes lo llaman necesitan recordar los números:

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

- Asigna el estado en cada camino a través del procedimiento, incluido el camino exitoso.
- Cuando el procedimiento falla, deja sus otros resultados sin cambios, así como `withdraw` deja intacto `balance`.

Quien hace la llamada comprueba el estado después de la llamada y decide qué hacer:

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

Nada obliga a quien llama a mirar el estado, así que recuerda comprobarlo.

### Mensajes

Un estado le sirve bien a un programa, que tiene que decidir qué hacer, pero una persona necesita palabras.
Una función puede convertir un estado en un mensaje, con una construcción `select case`, del [concepto de Select Case][concept-select-case], y un resultado `character(len=:), allocatable`, del [concepto de cadenas][concept-strings]:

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

Una subrutina puede devolver un mensaje mediante un argumento `character(len=:), allocatable, intent(out)`.
Ese argumento no tiene valor cuando empieza la subrutina, así que dale uno, como `""`, antes de leerlo o de agregarle contenido.

### Errores de `read`

Una lectura con `read` de un string, del [concepto de formato de cadenas][concept-string-formatting], detiene el programa si el texto no es un número.
Con `iostat=`, en cambio, informa un estado, que es `0` si todo salió bien:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Detener el programa

`error stop` termina todo el programa de inmediato e informa un error:

```fortran
error stop "the account file is missing"
```

Úsalo solo para errores de los que el programa no puede recuperarse.
Un procedimiento al que llaman otros debería informar un estado en su lugar y dejar que quien llama decida.

En este track, `error stop` termina la ejecución de las pruebas, así que no se ejecuta ninguna prueba posterior; las pruebas nunca lo esperan.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
