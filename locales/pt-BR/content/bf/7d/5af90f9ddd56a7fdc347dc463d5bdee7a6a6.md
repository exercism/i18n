# Introdução

Um tipo derivado, do [conceito de Tipos derivados][concept-derived-types], pode conter procedimentos além de dados.
Um procedimento que pertence a um tipo é chamado de *procedimento vinculado ao tipo*, assim como um método em Python, Java ou C++.

## Vinculando um procedimento a um tipo

O tipo lista seus procedimentos depois de uma linha `contains`, dentro da definição do tipo.
Os procedimentos em si são escritos como de costume, depois do `contains` do próprio módulo:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

Cada linha `procedure` é uma *vinculação*.
`procedure :: increment` vincula a sub-rotina `increment` sob o próprio nome dela.
`procedure :: total => counter_total` vincula a função `counter_total` com o nome `total`.

## O objeto passado: `class`

O primeiro argumento de cada procedimento vinculado é o valor sobre o qual o procedimento é chamado, o *objeto passado*.
Ele é declarado com `class(counter)`, não com `type(counter)`: usar `type` é um erro de compilação.
`class` também aceita tipos construídos sobre `counter`, o que este conceito não aborda; por enquanto, use sempre `class` para o objeto passado.

O nome `self` é só uma convenção, como em Python; `this`, como em Java e C++, também é comum.
Uma sub-rotina que altera o objeto o declara como `intent(inout)`, e uma que só o lê o declara como `intent(in)`.

## Chamando um procedimento vinculado ao tipo

Um procedimento vinculado ao tipo é chamado com `%`, como um component.
O objeto passado não aparece na lista de argumentos: ele é o valor antes do `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Uma função precisa dos parênteses, mesmo sem argumentos: `c%total` é um erro de compilação.

Os outros argumentos vêm entre parênteses, como de costume.
Com uma vinculação `procedure :: add` para esta sub-rotina:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` soma 5 a `c%count`.

Um argumento também pode ser outro valor do mesmo tipo, declarado com `class(counter)` ou `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Com uma vinculação `procedure :: same_count`, `a%same_count(b)` compara `a` com `b`.

## Components privados

Um component declarado `private` só pode ser usado por código do próprio módulo do tipo:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Fora do módulo, `c%count` agora é um erro de compilação, então a única forma de alterar a contagem é por meio de `increment` e `add`, e a única forma de lê-la é `total`.
Isso permite que os procedimentos do módulo decidam como a contagem pode mudar: `add` poderia, por exemplo, ignorar um número negativo.

Um construtor de estrutura não pode receber um valor para um component privado fora do módulo.
Por isso, um módulo costuma oferecer uma função que constrói um novo valor.
É uma função comum do módulo, não uma vinculação, já que ainda não existe um valor sobre o qual chamá-la:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
