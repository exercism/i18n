# Introdução

## Erros

O Fortran não tem exceções: não existe `try` nem `catch`, como em Python, Java e JavaScript.
Em vez disso, um procedimento que pode falhar indica o que aconteceu através de um argumento, um *estado*, e quem chama verifica-o depois da chamada.

### Argumentos de estado

Um estado é normalmente um argumento `integer, intent(out)` de uma sub-rotina.
Por convenção, `0` significa que correu tudo bem e cada outro valor representa um tipo de falha.

Constantes nomeadas, declaradas com `parameter` como no [conceito Basics][concept-basics], dão um nome a cada valor, para que nem o procedimento nem quem o chama precisem de memorizar os números:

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

- Define o estado em todos os caminhos do procedimento, incluindo o de sucesso.
- Quando o procedimento falha, deixa os outros resultados como estão, tal como `withdraw` não mexe em `balance`.

Quem chama verifica o estado depois da chamada e decide o que fazer:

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

Nada obriga quem chama a olhar para o estado, por isso lembra-te de o verificar.

### Mensagens

Um estado serve bem a um programa, que tem de decidir o que fazer, mas uma pessoa precisa de palavras.
Uma função pode transformar um estado numa mensagem, com uma construção `select case`, do [conceito Select Case][concept-select-case], e um resultado `character(len=:), allocatable`, do [conceito Strings][concept-strings]:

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

Uma sub-rotina pode devolver uma mensagem através de um argumento `character(len=:), allocatable, intent(out)`.
Um argumento destes não tem valor quando a sub-rotina começa, por isso dá-lhe um, como `""`, antes de o leres ou de lhe adicionares algo.

### Erros do `read`

Um `read` a partir de uma string, do [conceito String Formatting][concept-string-formatting], faz parar o programa se o texto não for um número.
Com `iostat=`, indica antes um estado, que é `0` se tudo correu bem:

```fortran
character(len=10) :: text
integer :: n, status

text = "17 cm"
read(text, *, iostat=status) n   ! status => 0, n => 17

text = "tall"
read(text, *, iostat=status) n   ! status is not 0, and n has no useful value
```

### Parar o programa

`error stop` termina o programa inteiro de uma vez e indica um erro:

```fortran
error stop "the account file is missing"
```

Usa-o apenas para erros dos quais o programa não consegue recuperar.
Um procedimento que outros chamam deve antes indicar um estado e deixar a decisão a quem chama.

Neste percurso, `error stop` termina a execução dos testes, por isso não é executado nenhum teste posterior; os testes nunca contam com isso.

[concept-basics]: https://exercism.org/tracks/fortran/concepts/basics
[concept-select-case]: https://exercism.org/tracks/fortran/concepts/select-case
[concept-string-formatting]: https://exercism.org/tracks/fortran/concepts/string-formatting
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
