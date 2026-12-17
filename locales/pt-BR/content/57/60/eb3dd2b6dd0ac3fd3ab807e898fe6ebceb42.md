# Introdução

## Erros

Fortran não tem exceções: não existem `try` e `catch`, como em Python, Java e JavaScript.
Em vez disso, um procedimento que pode falhar informa o que aconteceu por meio de um argumento, um *status*, e quem chama confere esse status depois da chamada.

### Argumentos de status

Um status costuma ser um argumento `integer, intent(out)` de uma sub-rotina.
Por convenção, `0` significa que tudo deu certo, e cada outro valor representa um tipo de falha.

Constantes nomeadas, declaradas com `parameter` como no [conceito Basics][concept-basics], dão um nome a cada valor, para que nem o procedimento nem quem o chama precisem decorar os números:

```fortran
module bank
  implicit none

  integer, parameter :: success = 0
  integer, parameter :: invalid_amount = 1
  integer, parameter :: insufficient_funds = 2

contains

  subroutine withdraw(balance, amount, status)
    integer, intent(inout) :: balance
    integer, intent(in) :: amount
    integer, intent(out) :: status

    if (amount <= 0) then
      status = invalid_amount
    else if (amount > balance) then
      status = insufficient_funds
    else
      balance = balance - amount
      status = success
    end if
  end subroutine withdraw

end module bank
```

- Defina o status em todos os caminhos do procedimento, inclusive no caminho de sucesso.
- Quando o procedimento falha, deixe os outros resultados como estão, do mesmo jeito que `withdraw` não mexe em `balance`.

Quem chama confere o status depois da chamada e decide o que fazer:

```fortran
integer :: balance, status

balance = 100
call withdraw(balance, 30, status)
! status => success, balance => 70

call withdraw(balance, 500, status)
! status => insufficient_funds, balance => 70

if (status /= success) then
  ! handle the failure
end if
```

Nada obriga quem chama a olhar o status, então lembre-se de conferi-lo.

### Mensagens

Um status serve bem a um programa, que precisa decidir o que fazer, mas uma pessoa precisa de palavras.
Uma função pode transformar um status em uma mensagem, com uma construção `select case`, do [conceito Select Case][concept-select-case], e um resultado `character(len=:), allocatable`, do [conceito Strings][concept-strings]:

```fortran
function status_message(status) result(message)
  integer, intent(in) :: status
  character(len=:), allocatable :: message

  select case (status)
  case (success)
    message = "success"
  case (insufficient_funds)
    message = "not enough money in the account"
  case default
    message = "something went wrong"
  end select
end function status_message
```

Uma sub-rotina pode retornar uma mensagem por meio de um argumento `character(len=:), allocatable, intent(out)`.
Um argumento desses não tem valor quando a sub-rotina começa, então atribua um valor a ele, como `""`, antes de lê-lo ou de acrescentar algo a ele.

### Erros de `read`

Um `read` a partir de uma string, do [conceito String Formatting][concept-string-formatting], interrompe o programa se o texto não for um número.
Com `iostat=`, ele informa um status em vez disso, que é `0` se tudo deu certo:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Interrompendo o programa

`error stop` encerra o programa inteiro de uma vez e relata um erro:

```fortran
error stop "the account file is missing"
```

Use isso só para erros dos quais o programa não consegue se recuperar.
Um procedimento que outras partes chamam deve informar um status em vez disso e deixar a decisão para quem chama.

Nesta trilha, `error stop` encerra a execução dos testes, então nenhum teste depois dele roda; os testes nunca esperam que isso aconteça.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
