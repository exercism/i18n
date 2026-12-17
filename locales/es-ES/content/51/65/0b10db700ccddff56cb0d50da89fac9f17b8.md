# Introducción

## Condicionales

### Operadores de comparación

Fortran tiene seis operadores de comparación, que comparan dos números y dan un resultado `logical`, del [concepto de Boolean][concept-booleans]:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

«Distinto de» es `/=`, no `!=` como en muchos otros lenguajes: en Fortran, `!` inicia un comentario.

Cuando una comparación mezcla un `integer` con un `double precision`, el entero se convierte primero, como en la aritmética del [concepto de Números][concept-numbers].

Los resultados de los cálculos con `double precision` rara vez son exactos, así que no los compares con `==`. En su lugar, comprueba que su diferencia sea menor que un número pequeño, llamado *tolerancia*, como `1.0d-9`, que es 0,000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

Las comparaciones se aplican después de la aritmética y antes de los operadores lógicos, como `.and.` y `.or.`, así que no necesitan paréntesis:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

Las comparaciones no se pueden encadenar: `1 <= n <= 5` es un error de compilación, que en un `if` es solo `Syntax error in IF-expression`. Escribe `1 <= n .and. n <= 5` en su lugar.

### La construcción `if`

Una construcción `if` ejecuta un bloque de instrucciones solo cuando una condición es verdadera. La condición siempre va entre paréntesis, seguida de `then`. Debe ser de tipo `logical`: `if (n)`, donde `n` es un `integer`, es un error de compilación.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

Los bloques `else if` comprueban condiciones adicionales, y un bloque `else` se ejecuta cuando ninguna de ellas es verdadera. Fortran comprueba las condiciones de arriba abajo y ejecuta solo el bloque de la primera que sea verdadera.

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

En una función, asegúrate de que todos los caminos establezcan el resultado. De lo contrario, la función podría devolver un valor sin sentido.

### La instrucción `if`

Para una sola instrucción, existe una forma de una línea, sin `then` ni `end if`:

```fortran
if (n < 0) n = 0
```

No puede llevar un `else`.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
