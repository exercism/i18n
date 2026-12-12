# Introdução

O Fortran foi a primeira linguagem de programação de alto nível amplamente utilizada.
Surgiu em 1957 e continua a ser desenvolvida e usada em larga escala, sobretudo na computação científica.

Este track usa uma forma moderna da linguagem: o padrão Fortran 2008.
O teu código é compilado e testado com o compilador GNU Fortran, o GFortran.

## Módulos

Neste track, cada solução é um *módulo*, um contentor com nome para constantes e funções.
Os testes estão num programa separado, que usa o teu módulo.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` diz ao compilador para dar um erro se te esqueceres de declarar um nome.
  Inclui-o sempre.
- `contains` separa as declarações das funções.
- `!` inicia um comentário, que vai até ao fim da linha.
  Neste syllabus, `! =>` num exemplo de código mostra o valor de uma expressão.

Os ficheiros do exercício já contêm este esqueleto por ti.

## Declarações

O Fortran tem tipos estáticos: cada variável tem um tipo fixo, que *declaras* antes de usar a variável.
Este conceito usa apenas um tipo, `integer`, para números inteiros.

```fortran
integer :: width
```

O atributo `parameter` declara uma constante.
Tem obrigatoriamente de receber um valor, que nunca pode mudar:

```fortran
integer, parameter :: sides = 4
```

## Aritmética

`+`, `-` e `*` somam, subtraem e multiplicam, e os parênteses agrupam como seria de esperar.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Funções

Eis um módulo com uma constante e duas funções.
A primeira calcula o perímetro de um quadrado; a segunda calcula o perímetro de uma moldura, colocada à volta do quadrado com uma folga de cada lado:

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

Chamar as funções dá estes resultados:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- A primeira linha indica o tipo do resultado e, a seguir, o nome da função e os seus argumentos.
- Todas as declarações vêm primeiro, antes de quaisquer outras instruções.
- Cada argumento também tem de ser declarado.
  `intent(in)` indica que a função só o lê.
- Uma função pode declarar variáveis suas, como `outer_length`, para valores de que precisa pelo caminho.
- Para definir o resultado, atribui um valor ao próprio nome da função.
  Não podes escrever `return` com um valor, como farias em Python, Java ou JavaScript.
- As funções podem usar as constantes do módulo e podem chamar-se umas às outras por qualquer ordem.

Por convenção, os nomes são palavras em minúsculas separadas por sublinhados, como `frame_length`.
