# Acerca de

Un procedimiento puede recibir otro procedimiento como argumento y llamarlo.
Esto permite que un mismo procedimiento haga una tarea de muchas maneras: aplicar cualquier función a cada elemento de un array, contar los elementos que pasan cualquier prueba o encontrar el área bajo cualquier curva.

Lenguajes como Python, JavaScript y Julia tratan las funciones como valores, que se pueden guardar en variables, devolver desde otras funciones y escribir en el momento como funciones anónimas o lambdas.
Fortran es más limitado:

- un procedimiento se puede pasar como argumento, que es lo que cubre este concepto;
- no hay funciones anónimas ni lambdas, así que cada procedimiento que se pase debe escribirse y nombrarse de la manera habitual;
- un procedimiento no puede devolver otro procedimiento, y lo más parecido a una variable que guarda un procedimiento es un *puntero a procedimiento*, que este temario no cubre.

Esto hace que los argumentos de procedimiento de Fortran se parezcan más a los punteros a funciones de C que a las funciones de Python.

## Cómo pasar un procedimiento

Aquí hay una función que aplica otra función, `f`, a cada elemento de un array, de forma muy parecida a como lo hace `map` en Python y JavaScript:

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

El argumento `f` se declara con un bloque `interface`.
El bloque repite la primera línea y las declaraciones de una función, sin su cuerpo: dice qué tipo de función debe ser `f`, aquí una que recibe un `integer` y devuelve un `integer`.
Dentro de `apply_to_all`, `f` se llama como cualquier otra función.

Quien llama pasa el nombre de una función, sin paréntesis ni argumentos:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

El compilador comprueba que la función pasada coincida con la interfaz: sus argumentos, sus tipos e intenciones, y el tipo de su resultado.
Una discrepancia es un error de compilación, como `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Las subrutinas se pueden pasar de la misma manera, con un `subroutine` en el bloque de interfaz.

## Interfaces abstractas

Escribir el bloque de interfaz para cada argumento de procedimiento pronto se vuelve repetitivo.
Una *interfaz abstracta*, declarada una vez en el módulo antes de `contains`, le da un nombre a la interfaz:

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

Los nombres `int_function` e `int_test` son nombres de interfaces, no de funciones reales.
Una declaración `procedure` declara entonces un argumento con esa interfaz:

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

`procedure(int_test) :: test` significa lo mismo que un bloque de interfaz para `test`, pero es más corto, y cada procedimiento que recibe una prueba puede compartirlo.

## Un ejemplo: integración numérica

Los argumentos de procedimiento son un patrón antiguo y común en el código científico, que a menudo necesita un cálculo que funcione para cualquier función.
La regla del trapecio aproxima el área bajo una curva sumando las áreas de trapecios delgados:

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

## Argumentos de procedimiento opcionales

Un argumento de procedimiento puede ser `optional`, como en el [concepto de argumentos opcionales][concept-optional-arguments], y `present` indica si se proporcionó:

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

## Argumentos de procedimiento puros

Un procedimiento puro, del [concepto de procedimientos elementales][concept-elemental-procedures], solo puede llamar a procedimientos puros, y eso incluye sus argumentos de procedimiento.
Por eso la interfaz debe indicar `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Un procedimiento puro con un argumento declarado como `procedure(int_function)` produce un error de compilación: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
Y pasar una función que no es pura donde la interfaz dice `pure` es una discrepancia de interfaz.

## Qué se puede pasar

- Cualquier procedimiento de un módulo, ya sea una función o una subrutina, siempre que coincida con la interfaz.
- Un procedimiento elemental que escribas no se puede pasar: es un error de compilación, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  En su lugar, escribe una función que no sea elemental, o una función pura, y pásala.
- Solo algunas funciones intrínsecas se pueden pasar, y solo después de una declaración `intrinsic`, como `intrinsic :: dsqrt` en el procedimiento que llama.
  El nombre que se pasa debe ser un nombre *específico*, para un tipo: `sqrt` pasa la raíz cuadrada de un `real` predeterminado, así que para `double precision` es `dsqrt`, y para el valor absoluto de un `integer` es `iabs`.
  Muchas funciones intrínsecas, como `max` y `min`, no se pueden pasar en absoluto: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Por lo general, es más sencillo envolver la función intrínseca en una función propia y pasar esa.

### Procedimientos internos

Un procedimiento puede contener sus propios procedimientos, entre una sentencia `contains` y la sentencia `end` del propio procedimiento.
Estos *procedimientos internos* pueden usar las variables del procedimiento que los contiene y, desde Fortran 2008, se pueden pasar como argumentos:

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

`times_factor` usa `factor`, un argumento de `scaled_sum`, que es lo más cerca que llega Fortran a una clausura.
Pero GFortran construye esas llamadas con pequeños fragmentos de código en la pila, y el enlazador advierte que el programa `requires executable stack`.
Algunos sistemas no permiten ejecutar esos programas, así que ten cuidado al usar procedimientos internos como argumentos.

## Para seguir leyendo

- [Fortran-lang: procedimientos][ref-fortran-organising-code]
- [Intel Fortran: interfaces abstractas][web-intel-abstract-interface]
- [Intel Fortran: declaración `PROCEDURE`][web-intel-procedure]
- [Wikipedia: función de orden superior][wiki-higher-order-function]
- [Wikipedia: regla del trapecio][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
