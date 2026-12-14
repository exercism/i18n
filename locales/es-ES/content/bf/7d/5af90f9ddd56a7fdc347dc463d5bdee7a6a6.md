# Introducción

Un tipo derivado, del [concepto de tipos derivados][concept-derived-types], puede contener procedimientos además de datos.
Un procedimiento que pertenece a un tipo se denomina *procedimiento vinculado a un tipo*, de forma muy parecida a un método en Python, Java o C++.

## Vincular un procedimiento a un tipo

El tipo enumera sus procedimientos después de una línea `contains`, dentro de la definición del tipo.
Los procedimientos en sí se escriben como de costumbre, después del propio `contains` del módulo:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

Cada línea `procedure` establece una *vinculación*.
`procedure :: increment` vincula la subrutina `increment` con su propio nombre.
`procedure :: total => counter_total` vincula la función `counter_total` con el nombre `total`.

## El objeto pasado: `class`

El primer argumento de cada procedimiento vinculado es el valor sobre el que se llama al procedimiento, el *objeto pasado*.
Se declara con `class(counter)`, no con `type(counter)`: usar `type` es un error de compilación.
`class` también acepta tipos construidos sobre `counter`, algo que este concepto no abarca; por ahora, usa siempre `class` para el objeto pasado.

El nombre `self` es solo una convención, como en Python; `this`, como en Java y C++, también es habitual.
Una subrutina que cambia el objeto lo declara `intent(inout)`, y una que solo lo lee lo declara `intent(in)`.

## Llamar a un procedimiento vinculado a un tipo

Se llama a un procedimiento vinculado a un tipo con `%`, igual que a un componente.
El objeto pasado no forma parte de la lista de argumentos: es el valor que va antes del `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Una función necesita sus paréntesis, incluso sin argumentos: `c%total` es un error de compilación.

Los demás argumentos van a continuación entre paréntesis, como de costumbre.
Con una vinculación `procedure :: add` para esta subrutina:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` suma 5 a `c%count`.

Un argumento también puede ser otro valor del mismo tipo, declarado con `class(counter)` o `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Con una vinculación `procedure :: same_count`, `a%same_count(b)` compara `a` con `b`.

## Componentes privados

Un componente declarado `private` solo puede usarlo el código del propio módulo del tipo:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Fuera del módulo, `c%count` es ahora un error de compilación, así que la única forma de cambiar el recuento es mediante `increment` y `add`, y la única forma de leerlo es `total`.
Esto permite que los procedimientos del módulo decidan cómo puede cambiar el recuento: `add` podría, por ejemplo, ignorar un número negativo.

Fuera del módulo, no se puede dar un valor a un componente privado mediante un constructor de estructura.
Por eso, un módulo suele proporcionar una función que crea un valor nuevo.
Es una función de módulo normal, no una vinculación, ya que todavía no hay ningún valor sobre el que llamarla:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
