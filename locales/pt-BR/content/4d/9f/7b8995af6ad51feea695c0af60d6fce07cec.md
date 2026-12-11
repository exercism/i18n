# Dicas

## Geral

- Use `string match ?-nocase? pattern string` para todas as tarefas.
- Sempre coloque os padrões glob literais entre chaves `{...}`, para que o Tcl não interprete `[...]` nem `\` antes de `string match` ser executado.
- Consulte a [página de manual do `string` do Tcl][tcl-string] para ver todos os detalhes da sintaxe de `string match` e de glob.

## 1. Corresponder um caminho a um padrão glob

- Passe `$pattern` e `$path` diretamente para `string match`.

## 2. Corresponder um caminho sem diferenciar maiúsculas de minúsculas

- Passe a opção `-nocase` antes de `$pattern` e `$path` em `string match`.

## 3. Verificar se um caminho de API é versionado

- Combine o prefixo literal `/api/v`, uma classe de caractere de um dígito `[0-9]`, uma `/` literal e `*` para o restante do caminho.

## 4. Detectar uma rota com curinga

- Escape o asterisco literal com `\*` e coloque `*` dos dois lados para corresponder a qualquer posição em `$route`.

## 5. Validar uma tag entre colchetes

- Escape os colchetes de abertura e fechamento como `\[` e `\]`.
- Combine `?` (um caractere) com `*` (zero ou mais caracteres) entre os colchetes para exigir pelo menos um caractere dentro deles.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
