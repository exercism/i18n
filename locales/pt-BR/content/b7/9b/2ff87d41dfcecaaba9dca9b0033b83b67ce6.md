# Introdução

## Máscaras de array

Uma *máscara* é um array `logical` que seleciona alguns elementos de outro array, os elementos em que a máscara é `.true.`.
Uma comparação em um array inteiro gera uma máscara, como no [conceito de operações com arrays][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Muitas funções embutidas, como `mod`, também funcionam em cada elemento de um array, e `.and.`, `.or.` e `.not.` combinam máscaras elemento por elemento:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### O argumento `mask`

Reduções como `sum`, `product`, `maxval` e `minval` aceitam um argumento `mask` opcional, o que faz com que usem apenas os elementos em que a máscara é `.true.`.
Ele é escrito com seu nome, `mask=`, assim como `dim=` em `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Selecionando elementos: `pack`

`pack(array, mask)` fornece um novo array com os elementos em que a máscara é `.true.`, na ordem original:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

O tamanho do resultado é o número de elementos `.true.` na máscara, que é o que `count` retorna.

### Escolhendo elemento por elemento: `merge` e `where`

`merge(tsource, fsource, mask)` escolhe, para cada elemento, o elemento de `tsource` em que a máscara é `.true.` e o elemento de `fsource` em que ela é `.false.`.
Um único valor conta como esse valor em todos os elementos:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

A instrução `where` faz a mesma coisa alterando um array: atribui apenas aos elementos em que a máscara é `.true.` e deixa os outros como estão.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Pesquisando: `findloc`

`findloc(array, value, dim=1)` retorna a posição do primeiro elemento igual a `value`, ou `0` se não houver nenhum.
Assim como em `maxloc`, `dim=1` faz com que retorne um único `integer`:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Pesquisar `.true.` em uma máscara encontra o primeiro elemento que satisfaz uma condição:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
