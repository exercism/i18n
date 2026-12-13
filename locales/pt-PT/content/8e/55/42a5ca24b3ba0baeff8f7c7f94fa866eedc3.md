# Introdução

A álgebra linear é a matemática dos vetores e das matrizes, e o Fortran tem funções intrínsecas para as suas operações mais comuns.

## Vetores

Um vetor, como um ponto ou uma direção no plano, é um array de uma dimensão, geralmente de `double precision`.
Somar vetores, ou multiplicar um deles por um número, funciona elemento a elemento, como no conceito [Operações com arrays][concept-array-operations]:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` e `norm2`

`dot_product` multiplica dois vetores do mesmo tamanho elemento a elemento e soma os resultados:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

O produto interno de dois vetores de comprimento 1 é 1 quando apontam no mesmo sentido, 0 quando fazem um ângulo reto e -1 quando apontam em sentidos opostos.

`norm2` dá o comprimento de um vetor, ou seja, a raiz quadrada da soma dos quadrados dos seus elementos.
Dividir um vetor pelo seu comprimento dá um vetor de comprimento 1 que aponta no mesmo sentido, o que se chama *normalizar* o vetor:

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

Tal como `sum`, `norm2` recebe um argumento `dim`, por isso `norm2(m, dim=1)` dá o comprimento de cada coluna de uma matriz `m`.

## Multiplicação de matrizes: `matmul`

`a * b` multiplica duas matrizes elemento a elemento, o que não é o produto de matrizes.
`matmul(a, b)` já é: cada elemento do resultado é o produto interno de uma linha de `a` com uma coluna de `b`.
Portanto, o número de colunas de `a` tem de ser igual ao número de linhas de `b`, e o resultado tem as linhas de `a` e as colunas de `b`:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

O `&` no fim de uma linha continua a instrução na linha seguinte.

`matmul` também multiplica uma matriz por um vetor, que trata como uma coluna:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Rotação

Multiplicar por uma *matriz de rotação* roda os vetores no plano em torno da origem.
Esta matriz roda-os no sentido contrário ao dos ponteiros do relógio, num ângulo θ:

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` e `cos` recebem o ângulo em *radianos*: uma volta completa são 2π radianos e um ângulo reto é π/2.
O Fortran não tem nenhuma constante para π, mas `acos`, o cosseno inverso, dá-a, pois o ângulo cujo cosseno é -1 é π.
Uma constante `parameter` pode ser calculada por uma função intrínseca como esta:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Comparar resultados

Como explica o conceito [Números][concept-numbers], os resultados de cálculos com `double precision` raramente são exatos, como mostra `cos(pi / 2)`.
Por isso, compara-os com uma tolerância em vez de usares `==`:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
