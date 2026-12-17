# Introdução

## Strings

### O tipo `character`

O tipo de string do Fortran se chama `character`.
Um literal de string é escrito entre aspas duplas ou aspas simples:

```fortran
"Hello"
'Hello'
```

Todo valor `character` tem um *comprimento*, que faz parte do seu tipo.
Uma variável declarada com `character(len=n)` sempre contém exatamente `n` caracteres.
Um valor mais curto é preenchido com espaços em branco no final, e um valor mais longo é cortado:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Sem um comprimento, como em `character :: initial`, o comprimento é 1.

Uma constante pode obter seu comprimento a partir do valor dela, com `len=*`:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

Neste programa de estudos, os resultados que são strings são mostrados com aspas duplas, para que os espaços em branco no final possam ser vistos.

### Strings como argumentos e resultados

Uma função que recebe uma string a declara com `len=*`, para aceitar uma string de qualquer comprimento.

Uma variável declarada com `character(len=:), allocatable` tem um *comprimento diferido*: ela assume o comprimento do valor atribuído a ela.
Uma função que retorna uma string geralmente declara seu resultado dessa forma, para que o resultado tenha exatamente o comprimento necessário.
Uma função assim precisa da cláusula `result`, que dá ao resultado um nome próprio, para que ele possa ser declarado como qualquer outra variável.
Neste exemplo, o resultado se chama `greeting`, e a função o define atribuindo a `greeting`, e não a `greet`:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Comprimento e espaços em branco

| Função        | Resultado                                             |
| ------------- | ----------------------------------------------------- |
| `len(s)`      | o comprimento de `s`, incluindo quaisquer espaços em branco no final |
| `trim(s)`     | `s` sem os espaços em branco no final                 |
| `adjustl(s)`  | `s` com os espaços em branco do início movidos para o final |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` mantém o comprimento da string, então `trim(adjustl(s))` remove os espaços em branco das duas extremidades.

### Juntando strings

O operador `//` junta duas strings.
O comprimento do resultado é a soma dos comprimentos delas, então os espaços em branco no final da primeira string ficam no meio:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Substrings

`s(i:j)` é a parte de `s` da posição `i` até a posição `j`, incluindo as duas extremidades.
As posições começam em 1, e qualquer uma das extremidades pode ser omitida:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Se `j` for menor que `i`, a substring é vazia.
Caso contrário, as duas posições precisam estar dentro da string: o compilador geralmente não consegue verificá-las, e uma posição errada gera um resultado errado ou um travamento.

### Busca

`index(s, sub)` retorna a posição onde `sub` aparece pela primeira vez em `s`, ou `0` se não aparecer:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Comparando strings

`==` e `/=` comparam strings.
Antes de comparar duas strings de comprimentos diferentes, o Fortran preenche a mais curta com espaços em branco, então espaços em branco no final não fazem diferença:

```fortran
"abc" == "abc   "   ! => .true.
```
