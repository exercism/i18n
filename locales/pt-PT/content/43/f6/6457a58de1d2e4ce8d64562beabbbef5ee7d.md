# Sobre

As **compreensões de listas** (`[...]`) do MoonScript oferecem uma sintaxe declarativa para construir, com ciclos e filtros, tabelas de sequência cujos índices começam em 1.

## Sintaxe e formas

Cada compreensão de lista avalia uma expressão de saída em cada iteração de uma ou mais cláusulas `for` e reúne os resultados numa nova sequência:

- **Iteração sobre sequências**: `[expr for item in *seq]` (incluindo intervalos fatiados como `*seq[2, 4]`).
- **Intervalo numérico**: `[expr for i = start, stop]` ou `[expr for i = start, stop, step]` (incluindo `stop`, com `step` a valer `1` por omissão).
- **Filtragem**: `[expr for item in *seq when condition]` salta as iterações em que `condition` é `false` ou `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Os parênteses retos são o que faz disto uma compreensão.
Sem eles, uma cláusula `for` a seguir a uma instrução é um ciclo de uma só linha, que não constrói uma tabela.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## Compreensões com vários `for` e colocação do `when`

Podes encadear qualquer número de cláusulas `for` dentro de um único `[...]`.
As cláusulas executam-se da esquerda para a direita, do ciclo mais externo para o mais interno, e cada cláusula `for` pode ter a sua própria guarda `when`:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

As compreensões com vários `for` dão especialmente jeito para achatar uma sequência de sequências (`[item for inner in *outer for item in *inner]`) ou para construir todas as combinações a partir de várias sequências.

## Como é que as compreensões se compilam para Lua

O MoonScript compila uma compreensão de lista numa tabela local `_accum_0` e num contador `_len_0`, dentro de um bloco de âmbito `do ... end` do Lua, evitando assim a sobrecarga de `table.insert` em cada iteração:

```lua
-- doubled = [n * 2 for n in *nums]
local doubled
do
  local _accum_0 = { }
  local _len_0 = 1
  for _index_0 = 1, #nums do
    local n = nums[_index_0]
    _accum_0[_len_0] = n * 2
    _len_0 = _len_0 + 1
  end
  doubled = _accum_0
end
```

Se a expressão de saída for avaliada como `nil` numa iteração que não seja saltada por uma guarda `when`, o `_len_0` continua a ser incrementado e cria uma lacuna `nil` na sequência.
Usa sempre `when` para filtrar os itens indesejados, em vez de devolveres `nil`.

## Convenção de estilo do track

Por convenção do track, dá preferência a compreensões de listas em vez de ciclos `for` imperativos que chamam `table.insert` sobre um `{}` vazio, sempre que a transformação ou o filtro caiba de forma limpa numa compreensão.
Reserva os ciclos `for` de várias linhas para lógica complexa com estado, em que uma compreensão seria mais difícil de ler.
