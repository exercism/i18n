# Dicas

## Geral

- Sempre use chaves nas expressões de condição de `for` e `while` (`for {set i 0} {$i < $len} {incr i}` e `while {$days < $len}`), e não envolva subexpressões dentro de condições em `[expr {...}]`.
- Prefira `foreach` para percorrer todos os elementos de uma lista em ordem, e `for` quando estiver trabalhando com limites de índice específicos ou incrementos personalizados.
- Os comandos de laço do Tcl retornam `""`, então inicialize uma variável acumuladora antes do laço e retorne o valor dela depois.
- Veja o [conceito de laços][loops], o [conceito de listas][lists] e as páginas oficiais do manual do Tcl 9.0 para [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] e [`continue`][tcl-continue].

## 1. Calcular o número total de pássaros visitantes

- Use `foreach` para iterar sobre cada contagem diária em `$birdsPerDay` (passando um nome de variável sem `$` como primeiro argumento).
- Some a contagem de cada dia a um total acumulado com `incr`.

## 2. Calcular o número de pássaros visitantes em uma semana específica

- Calcule o índice inicial de `$week` com `expr {($week - 1) * 7}` e o índice final exclusivo como `7` dias depois.
- Use um laço `for` do índice inicial até o índice final, acessando cada elemento com `lindex`.

## 3. Corrigir um erro de contagem

- Lembre-se de que `incr` aceita um argumento de incremento (`incr i 2`), que você pode colocar diretamente no script `next` de um laço `for`.
- Leia o elemento atual com `lindex`, some `1` e atualize a variável local `birdsPerDay` no índice `$i` com `lset`.

## 4. Descobrir quantos dias foram necessários para atingir uma contagem alvo de pássaros

- Trate `$target <= 0` logo no início retornando `0`.
- Use um laço `while` que continua enquanto ainda houver dias em `$birdsPerDay` e seu total acumulado ainda estiver abaixo de `$target` (ou saia antes com `break` quando `$total >= $target`).
- Depois que o laço terminar, verifique se `$total` atingiu `$target` para decidir entre retornar a contagem de dias ou `-1`.

## 5. Somar as contagens de pássaros nos dias movimentados antes de uma falha da câmera

- Itere sobre `$birdsPerDay` com `foreach` para inspecionar a contagem de cada dia.
- Se a contagem for `-1`, saia do laço imediatamente com `break`.
- Se a contagem for menor que `5`, pule o resto da iteração com `continue` antes de somar ao seu total de dias movimentados.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
