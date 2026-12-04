# Booleans

Em Tcl, os resultados booleanos canónicos são representados pelos inteiros `1` (verdadeiro) e `0` (falso).
Ao mesmo tempo, os comandos e as expressões de Tcl aceitam um conjunto rico de strings booleanas que não distinguem maiúsculas de minúsculas.
O Tcl guarda em cache uma representação interna booleana nativa após a primeira verificação, para que as avaliações repetidas continuem rápidas.

## Vocabulário booleano e o que conta como verdadeiro

O Tcl reconhece duas categorias sobrepostas de valores em contextos booleanos, conforme o comando usado:

| Categoria | Valores verdadeiros | Valores falsos | Aceites por |
| --- | --- | --- | --- |
| Literais booleanos | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Números arbitrários | Qualquer inteiro ou número de vírgula flutuante diferente de zero (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (mas não `string is boolean`) |

As palavras booleanas **não distinguem maiúsculas de minúsculas** (`True`, `YES`, `oFf`), e o Tcl também aceita qualquer **prefixo não ambíguo** de uma palavra booleana (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

A letra isolada `"o"` é rejeitada (`expected boolean value but got "o"`) porque é ambígua entre `on` e `off`.
No código que escreves, dá preferência a `1`/`0` canónicos ou às palavras completas `true`/`false`, pela clareza; a correspondência por prefixo existe sobretudo para lidar com valores de entrada interativos ou de configuração.

~~~~exercism/note
Porque é que o Tcl aceita `yes`/`no`, `on`/`off` e prefixos abreviados como booleanos?
O Tcl nasceu em 1988 como linguagem de comandos interativa integrada em ferramentas para estações de trabalho, por isso `yes`/`no` e os atalhos por prefixo (`y`, `n`, `t`, `f`) foram incluídos para poupar quem escrevia na linha de comandos.
`on` e `off` foram acrescentados em 1992, durante o desenvolvimento inicial do Tk, para corresponder aos ficheiros de recursos do X11 (`.Xdefaults`) e às opções de widgets e canais ao estilo de interruptor.
~~~~

### Palavras soltas em `expr`

Dentro de `expr {...}`, as palavras sem aspas são normalmente rejeitadas como erros de sintaxe (`invalid bareword`), com duas exceções: as palavras booleanas reconhecidas (incluindo os seus prefixos não ambíguos) e os valores de vírgula flutuante `Inf`/`NaN`.
Isso permite que `true`, `false`, `yes`, `no`, `on` e `off` apareçam diretamente como literais em expressões entre chavetas:

```tcl
puts [expr {true && !off}]
# => 1
```

## Operadores lógicos e precedência em `expr`

O `expr` disponibiliza três operadores lógicos, apresentados do mais alto para o mais baixo nível de precedência:

| Operador | Aridade | Precedência | Descrição |
| --- | --- | --- | --- |
| `!` | Prefixo unário | Mais alta | NÃO lógico (`1` se o operando for falso, `0` se for verdadeiro) |
| `&&` | Infixo binário | Intermédia | E lógico com curto-circuito |
| `\|\|` | Infixo binário | Mais baixa | OU lógico com curto-circuito |

Os três operadores devolvem sempre `1` ou `0`:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Avaliação de curto-circuito

`&&` e `||` avaliam primeiro o operando da esquerda e só avaliam o da direita se for necessário:

- Em `a && b`, se `a` for falso, o `expr` devolve imediatamente `0` sem avaliar `b`.
- Em `a || b`, se `a` for verdadeiro, o `expr` devolve imediatamente `1` sem avaliar `b`.

O curto-circuito permite proteger uma expressão que, de outra forma, falharia com um valor de entrada inválido:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Como `[string is boolean -strict $raw]` devolve `0`, o `expr` nunca tenta interpretar `$raw` como um booleano.

### Normalizar valores com `bool()`

Um `expr` com um único operando devolve esse operando sem o converter (`expr {"true"}` é avaliado como `"true"`, e `expr {42}` é avaliado como `42`).
Quando um procedimento precisa de devolver um `1` ou `0` canónico a partir de uma variável que pode conter `"yes"`, `"false"` ou um número que não seja booleano, envolve-a em `bool()` (que corresponde a `::tcl::mathfunc::bool`) ou nega-a duas vezes com `!!`:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Operadores lógicos vs. operadores bit a bit

Não confundas os operadores lógicos `&&` e `||` com os operadores bit a bit `&` e `|`, que têm um único caráter:

- `&&` e `||` aceitam qualquer palavra booleana ou número, usam curto-circuito e devolvem sempre `1` ou `0`.
- `&` e `|` aceitam **apenas inteiros** (falham com `"true"` ou `1.5`), avaliam **os dois** lados de imediato e calculam um resultado bit a bit (`expr {2 & 1}` dá `0`, mesmo que tanto `2` como `1` contem como verdadeiros!).

## Inspecionar strings booleanas com `string is`

Para validar texto não fidedigno sem desencadear uma exceção, usa a família de comandos `string is`:

- `string is boolean ?-strict? string`: devolve `1` se `string` for um literal booleano válido e `0` caso contrário.
- `string is true ?-strict? string`: devolve `1` se `string` for um literal verdadeiro válido (`1`, `true`, `yes`, `on` ou um prefixo não ambíguo).
- `string is false ?-strict? string`: devolve `1` se `string` for um literal falso válido (`0`, `false`, `no`, `off` ou um prefixo não ambíguo).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Comportamentos essenciais a reter:

- **Passa sempre `-strict` para validação**: historicamente, `string is <class> ""` devolve `1` para uma string vazia, para que os campos de formulário interativos possam ficar em branco enquanto se escreve.
  Ao passar `-strict`, as strings vazias passam a devolver `0`.
- **Apenas o vocabulário booleano**: ao contrário de `expr` e de `bool()`, `string is boolean` rejeita inteiros e números de vírgula flutuante em geral, como `2`, `-1`, `0x1` ou `0.0`.

## Armadilhas comuns

- **Comparar booleanos com `==`**: nunca escrevas `expr {$flag == true}` nem `expr {$flag == 1}`.
  Em Tcl, o `==` só faz comparação numérica quando ambos os operandos são números; caso contrário, compara strings, por isso `expr {"true" == 1}` e `expr {"yes" == "true"}` dão ambos `0`!
  Escreve `expr {bool($flag)}` (ou `expr {!$flag}` para negação) e, para comparar a equivalência lógica de dois booleanos, usa `expr {bool($a) == bool($b)}`.
- **Esperar que um `expr {$flag}` com um único argumento devolva `1` ou `0`**: `expr {$flag}` devolve `"true"` se `$flag` for `"true"`.
  Usa `expr {bool($flag)}` quando precisas de um valor devolvido de `1` ou `0`.
- **Esquecer o `-strict` em `string is boolean`**: `[string is boolean ""]` é avaliado como `1`, ao passo que `expr {bool("")}` gera um erro.
  Escreve sempre `string is boolean -strict $val`.
- **Usar `&` ou `|` em vez de `&&` ou `||`**: `&` e `|` isolados são operadores bit a bit sobre inteiros, que nem usam curto-circuito nem aceitam palavras como `"true"`.
