# Introdução

Um tipo derivado, do [conceito Tipos Derivados][concept-derived-types], pode conter procedimentos e também dados.
Um procedimento que pertence a um tipo chama-se *procedimento vinculado ao tipo*, tal como um método em Python, Java ou C++.

## Vincular um procedimento a um tipo

O tipo lista os seus procedimentos depois de uma linha `contains`, dentro da definição do tipo.
Os procedimentos em si escrevem-se como habitualmente, depois do `contains` do próprio módulo:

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
`procedure :: increment` vincula a sub-rotina `increment` com o seu próprio nome.
`procedure :: total => counter_total` vincula a função `counter_total` com o nome `total`.

## O objeto passado: `class`

O primeiro argumento de cada procedimento vinculado é o valor sobre o qual o procedimento é chamado, o *objeto passado*.
Declara-se com `class(counter)`, não com `type(counter)`: usar `type` é um erro de compilação.
`class` também aceita tipos construídos por cima de `counter`, algo que este conceito não aborda; por agora, usa sempre `class` para o objeto passado.

O nome `self` é apenas uma convenção, como em Python; `this`, como em Java e C++, também é comum.
Uma sub-rotina que altera o objeto declara-o `intent(inout)`, e uma que só o lê declara-o `intent(in)`.

## Chamar um procedimento vinculado ao tipo

Um procedimento vinculado ao tipo chama-se com `%`, tal como um component.
O objeto passado não está na lista de argumentos: é o valor antes do `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Uma função precisa dos seus parênteses, mesmo sem argumentos: `c%total` é um erro de compilação.

Os restantes argumentos vêm a seguir, entre parênteses, como habitualmente.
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

Fora do módulo, `c%count` é agora um erro de compilação, por isso a única forma de alterar a contagem é através de `increment` e `add`, e a única forma de a ler é `total`.
Isto permite que os procedimentos do módulo decidam como a contagem pode mudar: `add` poderia, por exemplo, ignorar um número negativo.

Fora do módulo, não se pode dar um valor a um component privado num construtor de estrutura.
Por isso, um módulo costuma fornecer uma função que cria um novo valor.
É uma função de módulo normal, não uma vinculação, pois ainda não há nenhum valor sobre o qual a chamar:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
