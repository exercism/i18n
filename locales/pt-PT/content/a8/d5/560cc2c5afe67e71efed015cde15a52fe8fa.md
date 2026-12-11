# Dicas

## Geral

- Coloca sempre chavetas nas expressões de condição do `for` e do `while` (`for {set i 0} {$i < $len} {incr i}` e `while {$days < $len}`), e não envolvas as subexpressões dentro das condições em `[expr {...}]`.
- Prefere `foreach` quando percorres todos os elementos de uma lista por ordem, e `for` quando trabalhas com limites de índice específicos ou passos personalizados.
- Os comandos de ciclo do Tcl devolvem `""`, por isso inicializa uma variável acumuladora antes do ciclo e devolve-a no fim.
- Consulta o [conceito de ciclos][loops], o [conceito de listas][lists] e as páginas do manual oficial do Tcl 9.0 para [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] e [`continue`][tcl-continue].

## 1. Calcula o número total de aves visitantes

- Usa `foreach` para percorrer cada contagem diária em `$birdsPerDay` (passando um nome de variável sem `$` como primeiro argumento).
- Soma a contagem de cada dia a um total acumulado com `incr`.

## 2. Calcula o número de aves visitantes numa semana específica

- Calcula o índice inicial de `$week` com `expr {($week - 1) * 7}` e o índice final exclusivo como `7` dias depois.
- Usa um ciclo `for` do índice inicial ao índice final, indexando cada elemento com `lindex`.

## 3. Corrige um erro de contagem

- Lembra-te de que `incr` aceita um argumento de passo (`incr i 2`), que podes colocar diretamente no script `next` de um ciclo `for`.
- Lê o elemento atual com `lindex`, soma `1` e atualiza a variável local `birdsPerDay` no índice `$i` com `lset`.

## 4. Descobre quantos dias foram precisos para atingir o número de aves pretendido

- Trata `$target <= 0` logo de início, devolvendo `0`.
- Usa um ciclo `while` que continua enquanto ainda houver dias em `$birdsPerDay` e o teu total acumulado continuar abaixo de `$target` (ou sai mais cedo com `break` assim que `$total >= $target`).
- Depois de o ciclo terminar, verifica se `$total` atingiu `$target` para decidires entre devolver a contagem de dias ou `-1`.

## 5. Soma as contagens de aves nos dias movimentados antes de uma avaria da câmara

- Percorre `$birdsPerDay` com `foreach` para inspecionar a contagem de cada dia.
- Se a contagem for `-1`, sai do ciclo imediatamente com `break`.
- Se a contagem for inferior a `5`, salta o resto da iteração com `continue` antes de a somares ao teu total de dias movimentados.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
