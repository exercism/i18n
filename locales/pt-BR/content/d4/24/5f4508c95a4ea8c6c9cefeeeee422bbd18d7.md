# Introdução

Fortran foi a primeira linguagem de programação de alto nível amplamente usada.
Ela surgiu em 1957 e continua sendo desenvolvida e muito utilizada, especialmente em computação científica.

Esta trilha usa uma forma moderna da linguagem, o padrão Fortran 2008.
Seu código é compilado e testado com o compilador GNU Fortran, o GFortran.

## Módulos

Nesta trilha, cada solução é um *módulo*, um contêiner nomeado para constantes e funções.
Os testes ficam em um programa separado, que usa o seu módulo.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` faz o compilador reportar um erro se você esquecer de declarar um nome.
  Sempre inclua essa linha.
- `contains` separa as declarações das funções.
- `!` inicia um comentário, que vai até o fim da linha.
  Neste material, `! =>` em um exemplo de código mostra o valor de uma expressão.

Os arquivos do exercício já trazem esse esqueleto pronto para você.

## Declarações

Fortran tem tipagem estática: cada variável tem um tipo fixo, que você *declara* antes de usar a variável.
Este conceito usa apenas um tipo, `integer`, para números inteiros.

```fortran
integer :: width
```

O atributo `parameter` declara uma constante.
Ela precisa receber um valor, que nunca pode mudar:

```fortran
integer, parameter :: sides = 4
```

## Aritmética

`+`, `-` e `*` somam, subtraem e multiplicam, e os parênteses agrupam como você já espera.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Funções

Veja um módulo com uma constante e duas funções.
A primeira calcula o perímetro de um quadrado, e a segunda calcula o perímetro de uma moldura colocada por fora do quadrado, com uma folga de cada lado:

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

- A primeira linha traz o tipo do resultado e, em seguida, o nome da função e seus argumentos.
- Todas as declarações vêm primeiro, antes de qualquer outra instrução.
- Cada argumento também precisa ser declarado.
  `intent(in)` indica que a função apenas lê esse argumento.
- Uma função pode declarar variáveis próprias, como `outer_length`, para guardar valores de que precisa ao longo do cálculo.
- Para definir o resultado, atribua um valor ao próprio nome da função.
  Você não pode escrever `return` com um valor, como faria em Python, Java ou JavaScript.
- As funções podem usar as constantes do módulo e podem chamar umas às outras em qualquer ordem.

Por convenção, os nomes são palavras em minúsculas separadas por underscores, como `frame_length`.
