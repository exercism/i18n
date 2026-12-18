# Introdução

## Máscaras de arrays

Uma *máscara* é um array `logical` que escolhe alguns elementos de outro array, os elementos em que a máscara é `.true.`.
Uma comparação sobre um array inteiro dá uma máscara, como no [conceito Operações com arrays][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Muitas funções incorporadas, como `mod`, também funcionam em todos os elementos de um array, e `.and.`, `.or.` e `.not.` combinam máscaras elemento a elemento:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### O argumento `mask`

As reduções como `sum`, `product`, `maxval` e `minval` aceitam um argumento `mask` opcional, que as faz usar apenas os elementos em que a máscara é `.true.`.
Escreve-se com o nome, `mask=`, tal como se fazia com `dim=` em `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Selecionar elementos: `pack`

`pack(array, mask)` dá um novo array com os elementos em que a máscara é `.true.`, pela ordem original:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

O tamanho do resultado é o número de elementos `.true.` da máscara, que é o que `count` devolve.

### Escolher elemento a elemento: `merge` e `where`

`merge(tsource, fsource, mask)` escolhe, para cada elemento, o elemento de `tsource` onde a máscara é `.true.` e o elemento de `fsource` onde é `.false.`.
Um único valor conta como esse valor em todos os elementos:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

A instrução `where` faz o mesmo trabalho alterando um array: só atribui aos elementos em que a máscara é `.true.` e deixa os outros em paz.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Procurar: `findloc`

`findloc(array, value, dim=1)` dá a posição do primeiro elemento igual a `value`, ou `0` se não houver nenhum.
Tal como em `maxloc`, `dim=1` faz com que devolva um único `integer`:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Procurar `.true.` numa máscara encontra o primeiro elemento que cumpre uma condição:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
