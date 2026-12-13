# Introducción

El álgebra lineal es la rama de las matemáticas que estudia los vectores y las matrices, y Fortran incorpora funciones integradas para sus operaciones más habituales.

## Vectores

Un vector, como un punto o una dirección en el plano, es un array de una dimensión, normalmente de `double precision`.
Sumar vectores, o multiplicar uno por un número, funciona elemento por elemento, como en el [concepto de operaciones con arrays][concept-array-operations]:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` y `norm2`

`dot_product` multiplica dos vectores del mismo tamaño elemento por elemento y suma los resultados:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

El producto escalar de dos vectores de longitud 1 es 1 cuando apuntan en la misma dirección, 0 cuando forman un ángulo recto y -1 cuando apuntan en direcciones opuestas.

`norm2` da la longitud de un vector, la raíz cuadrada de la suma de los cuadrados de sus elementos.
Dividir un vector por su longitud da un vector de longitud 1 que apunta en la misma dirección, lo que se llama *normalizar* el vector:

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

Al igual que `sum`, `norm2` acepta un argumento `dim`, así que `norm2(m, dim=1)` da la longitud de cada columna de una matriz `m`.

## Multiplicación de matrices: `matmul`

`a * b` multiplica dos matrices elemento por elemento, lo que no es el producto de matrices.
`matmul(a, b)` calcula el producto de matrices: cada elemento del resultado es el producto escalar de una fila de `a` y una columna de `b`.
Por tanto, el número de columnas de `a` debe ser igual al número de filas de `b`, y el resultado tiene las filas de `a` y las columnas de `b`:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

El `&` al final de una línea continúa la instrucción en la línea siguiente.

`matmul` también multiplica una matriz por un vector, al que trata como una columna:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Rotación

Multiplicar por una *matriz de rotación* gira los vectores del plano alrededor del origen.
Esta matriz los gira un ángulo θ en sentido antihorario:

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` y `cos` toman el ángulo en *radianes*: una vuelta completa son 2π radianes y un ángulo recto es π/2.
Fortran no tiene una constante para π, pero `acos`, el arcocoseno, la proporciona, ya que el ángulo cuyo coseno es -1 es π.
Una constante `parameter` puede calcularse mediante una función integrada de este tipo:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Comparar resultados

Como explica el [concepto de números][concept-numbers], los resultados de los cálculos con `double precision` rara vez son exactos, como muestra `cos(pi / 2)`.
Así que compáralos con una tolerancia, en lugar de con `==`:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
