# Introdução

## Strings

### O tipo `character`

O tipo string de Fortran chama-se `character`.
Um literal string escreve-se entre aspas duplas ou aspas simples:

```fortran
"Hello"
'Hello'
```

Todos os valores `character` têm um *comprimento*, que faz parte do seu tipo.
Uma variável declarada com `character(len=n)` contém sempre exatamente `n` carateres.
Um valor mais curto é preenchido com espaços em branco no final, e um valor mais longo é cortado:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Sem comprimento, como em `character :: initial`, o comprimento é 1.

Uma constante pode obter o seu comprimento a partir do valor, com `len=*`:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

Neste curso, os resultados que são strings são mostrados com aspas duplas, para que se possam ver os espaços em branco nas extremidades.

### Strings como argumentos e resultados

Uma função que recebe uma string declara-a com `len=*`, para aceitar uma string de qualquer comprimento.

Uma variável declarada com `character(len=:), allocatable` tem um *comprimento diferido*: assume o comprimento daquilo que lhe é atribuído.
Uma função que devolve uma string declara normalmente o seu resultado desta forma, para que o resultado tenha exatamente o comprimento necessário.
Uma função destas precisa da cláusula `result`, que dá ao resultado um nome próprio, para que possa ser declarado como qualquer outra variável.
Neste exemplo, o resultado chama-se `greeting`, e a função define-o através de uma atribuição a `greeting`, não a `greet`:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Comprimento e espaços em branco

| Função        | Resultado                                              |
| ------------- | ------------------------------------------------------ |
| `len(s)`      | o comprimento de `s`, incluindo quaisquer espaços em branco no final |
| `trim(s)`     | `s` sem os espaços em branco no final                   |
| `adjustl(s)`  | `s` com os espaços em branco do início movidos para o final |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` mantém o comprimento da string, pelo que `trim(adjustl(s))` remove os espaços em branco em ambas as extremidades.

### Juntar strings

O operador `//` junta duas strings.
O comprimento do resultado é a soma dos comprimentos das duas, pelo que os espaços em branco no final da primeira string ficam no meio:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Substrings

`s(i:j)` é a parte de `s` da posição `i` à posição `j`, incluindo ambas as extremidades.
As posições começam em 1 e qualquer uma das extremidades pode ser omitida:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Se `j` for menor que `i`, a substring fica vazia.
Caso contrário, ambas as posições têm de estar dentro da string: normalmente o compilador não as consegue verificar, e uma posição errada dá um resultado errado ou uma falha.

### Pesquisa

`index(s, sub)` dá a posição onde `sub` aparece pela primeira vez em `s`, ou `0` se não aparecer:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Comparar strings

`==` e `/=` comparam strings.
Antes de comparar duas strings de comprimentos diferentes, Fortran preenche a mais curta com espaços em branco, pelo que os espaços em branco no final não fazem diferença:

```fortran
"abc" == "abc   "   ! => .true.
```
