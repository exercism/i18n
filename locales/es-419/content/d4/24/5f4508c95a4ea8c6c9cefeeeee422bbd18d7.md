# Introducción

Fortran fue el primer lenguaje de programación de alto nivel ampliamente usado.
Apareció por primera vez en 1957, y todavía se desarrolla y se usa mucho, sobre todo en computación científica.

Este track usa una forma moderna del lenguaje, el estándar Fortran 2008.
Tu código se compila y se prueba con el compilador de GNU Fortran, GFortran.

## Módulos

En este track, cada solución es un *módulo*, un contenedor con nombre para constantes y funciones.
Las pruebas están en un programa aparte, que usa tu módulo.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` le dice al compilador que reporte un error si olvidas declarar un nombre.
  Inclúyelo siempre.
- `contains` separa las declaraciones de las funciones.
- `!` inicia un comentario, que llega hasta el final de la línea.
  En este temario, `! =>` en un ejemplo de código muestra el valor de una expresión.

Los archivos del ejercicio ya traen este esquema para ti.

## Declaraciones

Fortran tiene tipado estático: cada variable tiene un tipo fijo, que *declaras* antes de usar la variable.
Este concepto usa un solo tipo, `integer`, para los números enteros.

```fortran
integer :: width
```

El atributo `parameter` declara una constante.
Hay que darle un valor, que nunca puede cambiar:

```fortran
integer, parameter :: sides = 4
```

## Aritmética

`+`, `-` y `*` suman, restan y multiplican, y los paréntesis agrupan como esperarías.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Funciones

Aquí tienes un módulo con una constante y dos funciones.
La primera calcula la distancia alrededor de un cuadrado, y la segunda calcula la distancia alrededor de un marco, colocado por fuera del cuadrado y con un hueco de cada lado:

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

Al llamar a las funciones obtienes estos resultados:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- La primera línea da el tipo del resultado y luego el nombre de la función y sus argumentos.
- Todas las declaraciones van primero, antes que cualquier otra sentencia.
- Cada argumento también debe declararse.
  `intent(in)` indica que la función solo lo lee.
- Una función puede declarar variables propias, como `outer_length`, para los valores que necesita en el camino.
- Para establecer el resultado, asigna un valor al nombre de la propia función.
  No puedes escribir `return` con un valor, como harías en Python, Java o JavaScript.
- Las funciones pueden usar las constantes del módulo y pueden llamarse entre sí en cualquier orden.

Por convención, los nombres son palabras en minúscula separadas por guiones bajos, como `frame_length`.
