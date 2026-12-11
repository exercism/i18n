# Introdução

## Tratamento de erros

Em Tcl, os erros não são objetos de exceção especiais; são **códigos de retorno** acompanhados por uma mensagem de erro e metadados.
A par do seu resultado normal (o valor produzido por `return` ou pelo último comando), cada comando produz também um código de estado inteiro interno: `0` (`ok`) para conclusão normal e `1` (`error`) quando ocorre um erro.
Normalmente só vês o valor do resultado, porque o Tcl trata `0` (`ok`) de forma silenciosa.
Quando um comando produz um código de erro (`1`), no entanto, o Tcl interrompe a execução normal e desenrola a pilha de chamadas até que um tratador de `try` ou `catch` o intercete ou até que o script termine.

### Lançar erros (`error`, `throw` e `return -code error`)

O Tcl oferece três formas principais de sinalizar um erro:

- `error message` lança um erro genérico com a mensagem indicada.
- `throw typeWords message` lança um erro com um código de erro estruturado (palavras separadas por espaços entre chavetas, como `{INPUT INVALID_PORT}`) e uma `message` legível por humanos.
- `return -code error -errorcode typeWords message` devolve um erro diretamente de um procedimento, com metadados opcionais.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Usa `throw` (ou `return -code error -errorcode ...`) sempre que quem chama precisar de distinguir categorias específicas de erro de forma programática.

### Tratamento estruturado com `try`

O comando `try` avalia um corpo e encaminha para as cláusulas `trap`, `on` e `finally`:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` corresponde a erros cujo `-errorcode` começa por `pattern` (por exemplo, `trap {INPUT}` corresponde a `{INPUT INVALID_PORT}`).
  As cláusulas são verificadas por ordem, por isso coloca os padrões mais específicos antes dos mais gerais.
- `on code {msgVar}` corresponde pelo código de retorno (`ok`, `error`, `return`, `break`, `continue` ou um número inteiro).
  `on error` captura qualquer erro, independentemente do seu `-errorcode`.
- `finally body` é sempre executado depois de o `try` (e qualquer tratador correspondente) terminar, quer tenha tido sucesso quer tenha lançado um erro.

A lista de variáveis `{msgVar}` também pode ser `{}` se não precisares da mensagem, ou `{msgVar optsVar}` para capturar também um dicionário de opções (os dicionários são abordados noutra parte do percurso de aprendizagem).

### Supressão rápida com `catch`

Para verificações simples, o `catch` avalia um script e devolve o seu código de retorno numérico (`0` para `ok`, `1` para `error`).
Também guarda o resultado do script (ou a mensagem de erro) numa variável opcional:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Para tratamento de erros com vários ramos ou garantias de limpeza, dá preferência ao `try` em vez do `catch`.
