# Introdução

## Condicionais

### Operadores de comparação

O Fortran tem seis operadores de comparação, que comparam dois números e devolvem um resultado `logical`, do [conceito de Boolean][concept-booleans]:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

«Diferente» é `/=`, e não `!=` como em muitas outras linguagens: no Fortran, `!` inicia um comentário.

Quando uma comparação mistura um `integer` com um `double precision`, o inteiro é convertido primeiro, tal como na aritmética do [conceito de Números][concept-numbers].

Os resultados de cálculos com `double precision` raramente são exatos, por isso não os compares com `==`. Em vez disso, verifica se a diferença entre eles é menor do que um número pequeno, chamado *tolerância*, como `1.0d-9`, que é 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

As comparações são aplicadas depois da aritmética e antes dos operadores lógicos, como `.and.` e `.or.`, por isso não precisam de parênteses:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

Não é possível encadear comparações: `1 <= n <= 5` é um erro de compilação, que num `if` é apenas `Syntax error in IF-expression`. Em vez disso, escreve `1 <= n .and. n <= 5`.

### A construção `if`

Uma construção `if` executa um bloco de instruções apenas quando uma condição é verdadeira.
A condição fica sempre entre parênteses, seguida de `then`.
Tem de ser um `logical`: `if (n)`, em que `n` é um `integer`, é um erro de compilação.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

Os blocos `else if` testam condições adicionais, e um bloco `else` é executado quando nenhuma delas é verdadeira.
O Fortran testa as condições de cima para baixo e executa apenas o bloco da primeira que for verdadeira.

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

Numa função, certifica-te de que todos os caminhos definem o resultado.
Caso contrário, a função pode devolver um valor sem significado.

### A condicional `if`

Para uma única instrução, existe uma forma de uma linha, sem `then` nem `end if`:

```fortran
if (n < 0) n = 0
```

Não pode ter um `else`.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
