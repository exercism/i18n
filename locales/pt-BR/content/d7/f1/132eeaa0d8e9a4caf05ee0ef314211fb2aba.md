# Introdução

## Tratamento de erros

No Tcl, erros não são objetos de exceção especiais: são **códigos de retorno** acompanhados de uma mensagem de erro e de metadados.
Além do resultado normal (o valor produzido por `return` ou pelo último comando), todo comando também produz um código de status inteiro interno: `0` (`ok`) para conclusão normal e `1` (`error`) quando ocorre um erro.
Normalmente você só vê o valor do resultado, porque o Tcl trata `0` (`ok`) em silêncio.
Quando um comando produz um código de erro (`1`), porém, o Tcl interrompe a execução normal e desenrola a pilha de chamadas até que um manipulador `try` ou `catch` o intercepte, ou até o script terminar.

### Lançando erros (`error`, `throw` e `return -code error`)

O Tcl oferece três formas principais de sinalizar um erro:

- `error message` lança um erro genérico com a mensagem fornecida.
- `throw typeWords message` lança um erro com um código de erro estruturado (palavras separadas por espaço entre chaves, como `{INPUT INVALID_PORT}`) e uma `message` legível para humanos.
- `return -code error -errorcode typeWords message` retorna um erro diretamente de um procedimento, com metadados opcionais.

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

Use `throw` (ou `return -code error -errorcode ...`) sempre que quem chama precisar distinguir categorias específicas de erro de forma programática.

### Tratamento estruturado com `try`

O comando `try` avalia um corpo e despacha para as cláusulas `trap`, `on` e `finally`:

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

- `trap pattern {msgVar}` corresponde a erros cujo `-errorcode` começa com `pattern` (por exemplo, `trap {INPUT}` corresponde a `{INPUT INVALID_PORT}`).
  As cláusulas são verificadas na ordem, então coloque os padrões mais específicos antes dos genéricos.
- `on code {msgVar}` corresponde pelo código de retorno (`ok`, `error`, `return`, `break`, `continue` ou um inteiro).
  `on error` captura qualquer erro, independentemente do `-errorcode`.
- `finally body` sempre roda depois que o `try` (e qualquer manipulador correspondente) termina, tenha ele dado certo ou gerado um erro.

A lista de variáveis `{msgVar}` também pode ser `{}` se você não precisar da mensagem, ou `{msgVar optsVar}` para capturar também um dicionário de opções (os dicionários são discutidos em outro ponto do percurso de aprendizado).

### Supressão rápida com `catch`

Para verificações simples, `catch` avalia um script e retorna seu código de retorno numérico (`0` para `ok`, `1` para `error`).
Ele também guarda o resultado do script (ou a mensagem de erro) numa variável opcional:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Para tratamento de erros com vários ramos ou para garantir a limpeza, prefira `try` a `catch`.
