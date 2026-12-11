# Dicas

## Geral

- Usa `string match ?-nocase? pattern string` em todas as tarefas.
- Coloca sempre os padrões glob literais entre chavetas `{...}`, para que o Tcl não interprete `[...]` nem `\` antes de o `string match` ser executado.
- Consulta a [página do manual do `string` do Tcl][tcl-string] para conheceres todos os detalhes do `string match` e da sintaxe dos padrões glob.

## 1. Fazer corresponder um caminho a um padrão glob

- Passa `$pattern` e `$path` diretamente ao `string match`.

## 2. Fazer corresponder um caminho sem distinguir maiúsculas de minúsculas

- Passa a opção `-nocase` antes de `$pattern` e `$path` no `string match`.

## 3. Verificar se é um caminho de API versionada

- Combina o prefixo literal `/api/v`, uma classe de carateres de um só algarismo `[0-9]`, uma barra `/` literal e `*` para qualquer parte final do caminho.

## 4. Detetar uma rota com curinga

- Escapa o asterisco literal com `\*` e rodeia-o com curingas `*` de ambos os lados, para corresponder em qualquer ponto de `$route`.

## 5. Validar uma etiqueta entre parênteses retos

- Escapa os parênteses retos de abertura e de fecho como `\[` e `\]`.
- Combina `?` (um caráter) com `*` (zero ou mais carateres) entre os parênteses retos, para exigires pelo menos um caráter lá dentro.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
