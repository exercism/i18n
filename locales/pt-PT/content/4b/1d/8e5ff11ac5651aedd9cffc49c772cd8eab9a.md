# Sobre

Um procedimento pode receber outro procedimento como argumento e chamá-lo.
Isto permite que um procedimento faça uma tarefa de várias formas: aplicar qualquer função a cada elemento de um array, contar os elementos que passam em qualquer teste ou encontrar a área sob qualquer curva.

Linguagens como Python, JavaScript e Julia tratam as funções como valores, que podem ser guardados em variáveis, devolvidos por outras funções e escritos na hora como funções anónimas, ou lambdas.
O Fortran é mais limitado:

- um procedimento pode ser passado como argumento, que é o que este conceito aborda;
- não há funções anónimas nem lambdas, por isso todos os procedimentos que são passados têm de ser escritos e ter nome, da forma habitual;
- um procedimento não pode devolver outro procedimento, e o mais próximo de uma variável que guarda um procedimento é um *apontador para procedimento*, que este programa de estudos não aborda.

Isto torna os argumentos de procedimento do Fortran mais próximos dos apontadores para funções em C do que das funções em Python.

## Passar um procedimento

Aqui está uma função que aplica outra função, `f`, a cada elemento de um array, tal como `map` faz em Python e JavaScript:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

O argumento `f` é declarado com um bloco `interface`.
O bloco repete a primeira linha e as declarações de uma função, sem o corpo: diz que tipo de função `f` tem de ser, neste caso uma que recebe um `integer` e devolve um `integer`.
Dentro de `apply_to_all`, `f` é chamado como qualquer outra função.

Quem chama passa o nome de uma função, sem parênteses nem argumentos:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

O compilador verifica se a função passada corresponde à interface: os seus argumentos, os respetivos tipos e intenções, e o tipo do resultado.
Uma incompatibilidade é um erro de compilação, como `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

As sub-rotinas podem ser passadas da mesma forma, com uma `subroutine` no bloco de interface.

## Interfaces abstratas

Escrever o bloco de interface para cada argumento de procedimento acaba por se tornar repetitivo.
Uma *interface abstrata*, declarada uma vez no módulo antes de `contains`, dá um nome à interface:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

Os nomes `int_function` e `int_test` são nomes de interfaces, não de funções reais.
Uma declaração `procedure` declara então um argumento com essa interface:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test` significa o mesmo que um bloco de interface para `test`, mas é mais curto, e todos os procedimentos que recebem um teste o podem partilhar.

## Um exemplo: integração numérica

Os argumentos de procedimento são um padrão antigo e comum em code científico, que muitas vezes precisa de um cálculo que funcione para qualquer função.
A regra do trapézio calcula aproximadamente a área sob uma curva, somando as áreas de trapézios estreitos:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## Argumentos de procedimento opcionais

Um argumento de procedimento pode ser `optional`, como no [conceito de Argumentos Opcionais][concept-optional-arguments], e `present` indica se foi fornecido:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## Argumentos de procedimento puros

Um procedimento puro, do [conceito de Procedimentos Elementais][concept-elemental-procedures], só pode chamar procedimentos puros, e isso inclui os seus argumentos de procedimento.
Por isso, a interface tem de indicar `pure`:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Um procedimento puro com um argumento declarado como `procedure(int_function)` é um erro de compilação, `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
E passar uma função que não é pura, quando a interface indica `pure`, é uma incompatibilidade de interface.

## O que pode ser passado

- Qualquer procedimento de um módulo, quer seja uma função ou uma sub-rotina, desde que corresponda à interface.
- Um procedimento elemental que escrevas não pode ser passado: é um erro de compilação, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Escreve uma função que não seja elemental, ou uma função pura, para passares em vez disso.
- Só algumas funções intrínsecas podem ser passadas, e apenas depois de uma declaração `intrinsic`, como `intrinsic :: dsqrt` no procedimento que faz a chamada.
  O nome passado tem de ser um nome *específico*, para um tipo: `sqrt` passa a raiz quadrada de um `real` por omissão, por isso para `double precision` é `dsqrt`, e para o valor absoluto de um `integer` é `iabs`.
  Muitas funções intrínsecas, como `max` e `min`, não podem ser passadas de todo: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Normalmente é mais simples envolver a função intrínseca numa função tua e passar essa função.

### Procedimentos internos

Um procedimento pode conter procedimentos próprios, entre uma instrução `contains` e a instrução `end` do próprio procedimento.
Estes *procedimentos internos* podem usar as variáveis do procedimento que os contém e, desde o Fortran 2008, podem ser passados como argumentos:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

`times_factor` usa `factor`, um argumento de `scaled_sum`, que é o mais próximo de uma closure que o Fortran permite.
Mas o GFortran constrói essas chamadas com pequenos pedaços de code na pilha, e o ligador avisa que o programa `requires executable stack`.
Alguns sistemas recusam-se a executar esses programas, por isso usa procedimentos internos como argumentos com cuidado.

## Leitura adicional

- [Fortran-lang: Procedimentos][ref-fortran-organising-code]
- [Intel Fortran: Interfaces abstratas][web-intel-abstract-interface]
- [Intel Fortran: declaração `PROCEDURE`][web-intel-procedure]
- [Wikipédia: Função de ordem superior][wiki-higher-order-function]
- [Wikipédia: Regra do trapézio][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
