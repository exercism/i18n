# Boolean

Em Tcl, os resultados Boolean canônicos são representados pelos inteiros `1` (verdadeiro) e `0` (falso).
Ao mesmo tempo, comandos e expressões de Tcl aceitam um conjunto rico de strings Boolean que não diferenciam maiúsculas de minúsculas.
O Tcl guarda em cache uma representação interna nativa de Boolean após a primeira verificação, para que avaliações repetidas continuem rápidas.

## Vocabulário Boolean e veracidade

O Tcl reconhece duas categorias sobrepostas de valores em contextos Boolean, dependendo do comando usado:

| Categoria | Valores verdadeiros | Valores falsos | Aceito por |
| --- | --- | --- | --- |
| Literais Boolean | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Números arbitrários | Qualquer int ou float diferente de zero (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (não `string is boolean`) |

As palavras Boolean **não diferenciam maiúsculas de minúsculas** (`True`, `YES`, `oFf`), e o Tcl também aceita qualquer **prefixo não ambíguo** de uma palavra Boolean (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

A letra isolada `"o"` é rejeitada (`expected boolean value but got "o"`), porque é ambígua entre `on` e `off`.
No código que você escreve, prefira o `1`/`0` canônico ou as palavras completas `true`/`false` pela clareza; a correspondência por prefixo existe principalmente para lidar com entradas interativas ou de configuração.

~~~~exercism/note
Por que o Tcl aceita `yes`/`no`, `on`/`off` e prefixos abreviados como Boolean?
O Tcl começou em 1988 como uma linguagem de comandos interativa embutida em ferramentas de estação de trabalho, então `yes`/`no` e atalhos de prefixo (`y`, `n`, `t`, `f`) já vinham embutidos para economizar digitação no prompt de comando.
`on` e `off` foram adicionados em 1992, durante o desenvolvimento inicial do Tk, para combinar com arquivos de recursos do X11 (`.Xdefaults`) e com opções de widgets e de canais no estilo switch.
~~~~

### Barewords em `expr`

Dentro de `expr {...}`, palavras sem aspas normalmente são rejeitadas como erros de sintaxe (`invalid bareword`), com duas exceções: palavras Boolean reconhecidas (incluindo seus prefixos não ambíguos) e `Inf`/`NaN` de ponto flutuante.
Isso permite que `true`, `false`, `yes`, `no`, `on` e `off` apareçam diretamente como literais em expressões entre chaves:

```tcl
puts [expr {true && !off}]
# => 1
```

## Operadores lógicos e precedência em `expr`

O `expr` oferece três operadores lógicos, listados da precedência mais alta para a mais baixa:

| Operador | Aridade | Precedência | Descrição |
| --- | --- | --- | --- |
| `!` | Prefixo unário | Mais alta | NOT lógico (`1` se o operando for falso, `0` se for verdadeiro) |
| `&&` | Infixo binário | Intermediária | AND lógico com curto-circuito |
| `\|\|` | Infixo binário | Mais baixa | OR lógico com curto-circuito |

Os três operadores sempre retornam `1` ou `0`:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Avaliação com curto-circuito

`&&` e `||` avaliam primeiro o operando da esquerda e só avaliam o da direita se for necessário:

- Em `a && b`, se `a` for falso, o `expr` retorna `0` imediatamente sem avaliar `b`.
- Em `a || b`, se `a` for verdadeiro, o `expr` retorna `1` imediatamente sem avaliar `b`.

O curto-circuito permite proteger uma expressão que, de outra forma, falharia com uma entrada inválida:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Como `[string is boolean -strict $raw]` retorna `0`, o `expr` nunca tenta interpretar `$raw` como Boolean.

### Normalizando valores com `bool()`

Um `expr` com um único operando retorna esse operando sem convertê-lo (`expr {"true"}` resulta em `"true"`, e `expr {42}` resulta em `42`).
Quando um procedimento precisa retornar um `1` ou `0` canônico a partir de uma variável que pode conter `"yes"`, `"false"` ou um número que não é Boolean, envolva-a em `bool()` (que resolve para `::tcl::mathfunc::bool`) ou aplique dupla negação com `!!`:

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

Não confunda os operadores lógicos `&&` e `||` com os operadores bit a bit de um único caractere `&` e `|`:

- `&&` e `||` aceitam qualquer palavra Boolean ou número, fazem curto-circuito e sempre retornam `1` ou `0`.
- `&` e `|` aceitam **apenas inteiros** (falham com `"true"` ou `1.5`), avaliam **os dois** lados de imediato e calculam um resultado bit a bit (`expr {2 & 1}` é `0`, mesmo que tanto `2` quanto `1` sejam verdadeiros!).

## Inspecionando strings Boolean com `string is`

Para validar texto não confiável sem disparar uma exceção, use a família de comandos `string is`:

- `string is boolean ?-strict? string`: retorna `1` se `string` for um literal Boolean válido, e `0` caso contrário.
- `string is true ?-strict? string`: retorna `1` se `string` for um literal verdadeiro válido (`1`, `true`, `yes`, `on` ou um prefixo não ambíguo).
- `string is false ?-strict? string`: retorna `1` se `string` for um literal falso válido (`0`, `false`, `no`, `off` ou um prefixo não ambíguo).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Comportamentos importantes para lembrar:

- **Passe sempre `-strict` para validação**: historicamente, `string is <class> ""` retorna `1` para uma string vazia, para que campos de formulário interativos possam ficar em branco enquanto são digitados.
  Com `-strict`, strings vazias retornam `0`.
- **Somente vocabulário Boolean**: diferente de `expr` e `bool()`, `string is boolean` rejeita inteiros e floats genéricos como `2`, `-1`, `0x1` ou `0.0`.

## Armadilhas comuns

- **Comparar Boolean com `==`**: nunca escreva `expr {$flag == true}` nem `expr {$flag == 1}`.
  No Tcl, `==` faz comparação numérica apenas quando os dois operandos são números; caso contrário, compara strings, então `expr {"true" == 1}` e `expr {"yes" == "true"}` resultam ambos em `0`!
  Escreva `expr {bool($flag)}` (ou `expr {!$flag}` para negação) e, para comparar dois Boolean por equivalência lógica, use `expr {bool($a) == bool($b)}`.
- **Esperar que um `expr {$flag}` de um único argumento retorne `1` ou `0`**: `expr {$flag}` retorna `"true"` se `$flag` for `"true"`.
  Use `expr {bool($flag)}` quando precisar de um valor de retorno `1` ou `0`.
- **Esquecer o `-strict` em `string is boolean`**: `[string is boolean ""]` resulta em `1`, enquanto `expr {bool("")}` gera um erro.
  Escreva sempre `string is boolean -strict $val`.
- **Usar `&` ou `|` no lugar de `&&` ou `||`**: `&` e `|` isolados são operadores bit a bit de inteiros que não fazem curto-circuito nem aceitam palavras como `"true"`.
