# Sobre

As **compreensões de listas** do MoonScript (`[...]`) oferecem uma sintaxe declarativa para construir tabelas de sequência com índices começando em 1 a partir de laços e filtros.

## Sintaxe e formas

Toda compreensão de lista avalia uma expressão de saída a cada iteração de uma ou mais cláusulas `for` e reúne os resultados em uma nova sequência:

- **Iteração sobre sequência**: `[expr for item in *seq]` (inclusive intervalos fatiados como `*seq[2, 4]`).
- **Intervalo numérico**: `[expr for i = start, stop]` ou `[expr for i = start, stop, step]` (incluindo `stop`, com `step` valendo `1` por padrão).
- **Filtragem**: `[expr for item in *seq when condition]` pula as iterações em que `condition` é `false` ou `nil`.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

Os colchetes são o que fazem dela uma compreensão.
Sem eles, uma cláusula `for` depois de uma instrução é um laço de uma linha, que não constrói uma tabela.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## Compreensões com vários `for` e posição do `when`

Você pode encadear quantas cláusulas `for` quiser dentro de um único `[...]`.
As cláusulas são executadas da esquerda para a direita, do laço mais externo para o mais interno, e qualquer cláusula `for` pode ter sua própria guarda `when`:

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

Compreensões com vários `for` são especialmente úteis para achatar uma sequência de sequências (`[item for inner in *outer for item in *inner]`) ou para montar todas as combinações a partir de várias sequências.

## Como as compreensões são compiladas para Lua

O MoonScript compila uma compreensão de lista em uma tabela local `_accum_0` e um contador `_len_0` dentro de um bloco de escopo `do ... end` do Lua, evitando o custo de `table.insert` a cada iteração:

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

Se a expressão de saída resultar em `nil` em uma iteração que não seja pulada por uma guarda `when`, `_len_0` ainda é incrementado e cria um buraco `nil` na sequência.
Sempre use `when` para filtrar os itens indesejados em vez de retornar `nil`.

## Convenção de estilo do track

Por convenção do track, prefira compreensões de listas a laços `for` imperativos que chamam `table.insert` em um `{}` vazio sempre que a transformação ou o filtro couber bem em uma compreensão.
Reserve laços `for` de várias linhas para lógica complexa com estado, em que uma compreensão seria mais difícil de ler.
