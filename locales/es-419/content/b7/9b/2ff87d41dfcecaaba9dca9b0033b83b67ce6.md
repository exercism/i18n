# Introducción

## Máscaras de arrays

Una *máscara* es un array `logical` que selecciona algunos elementos de otro array: aquellos en los que la máscara es `.true.`.
Una comparación sobre un array completo da como resultado una máscara, como en el [concepto de operaciones con arrays][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Muchas funciones integradas, como `mod`, también operan sobre cada elemento de un array, y `.and.`, `.or.` y `.not.` combinan máscaras elemento por elemento:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### El argumento `mask`

Las reducciones como `sum`, `product`, `maxval` y `minval` aceptan un argumento `mask` opcional, que hace que usen solo los elementos en los que la máscara es `.true.`.
Se escribe con su nombre, `mask=`, igual que `dim=` en `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Seleccionar elementos: `pack`

`pack(array, mask)` devuelve un array nuevo con los elementos en los que la máscara es `.true.`, en su orden original:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

El tamaño del resultado es la cantidad de elementos `.true.` de la máscara, que es lo que devuelve `count`.

### Elegir elemento por elemento: `merge` y `where`

`merge(tsource, fsource, mask)` elige, para cada elemento, el elemento de `tsource` donde la máscara es `.true.` y el elemento de `fsource` donde es `.false.`.
Un solo valor cuenta como ese valor en todos los elementos:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

La sentencia `where` hace lo mismo pero modificando un array: asigna solo a los elementos en los que la máscara es `.true.` y deja intactos los demás.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Buscar: `findloc`

`findloc(array, value, dim=1)` da la posición del primer elemento igual a `value`, o `0` si no hay ninguno.
Igual que con `maxloc`, `dim=1` hace que devuelva un solo `integer`:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Buscar `.true.` en una máscara encuentra el primer elemento que cumple una condición:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
