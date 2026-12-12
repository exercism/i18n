# Sobre

O módulo `re` reconhece **Parsing Expression Grammars** (PEGs) escritas como texto.
É construído sobre a biblioteca LPeg e carrega-se com `require 're'`.
As PEGs conseguem fazer coisas que os padrões de Lua não conseguem: escolher entre alternativas, repetir grupos, antecipar e reconhecer estruturas aninhadas.

## Funções

| Função | Resultado |
| --- | --- |
| `re.match subject, pattern, init` | para uma correspondência a começar em `init` (predefinição 1): as capturas ou, sem capturas, a posição a seguir à correspondência |
| `re.find subject, pattern, init` | as posições inicial e final da primeira correspondência a partir de `init`; as capturas não são devolvidas |
| `re.gsub subject, pattern, repl` | o texto de entrada com todas as correspondências substituídas |
| `re.compile pattern, defs` | um objeto de padrão reutilizável |

`match` e `find` devolvem `nil` em caso de falha.
`match` é **ancorado**: só tenta na posição inicial.
O padrão não tem de consumir todo o texto de entrada, por isso termina-o com `!.` quando for preciso.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

O argumento `repl` de `re.gsub` pode ser uma string, uma tabela ou uma função.
Numa string, `%1` representa a primeira captura e `%0` a correspondência completa; usa `%0` quando o padrão não tem capturas.
A tabela é consultada com a primeira captura, ou com a correspondência completa, e um resultado `nil` deixa a correspondência inalterada.
Ao contrário de `string.gsub`, uma função não pode devolver `nil` ou `false`, e uma tabela não pode conter `false`, senão `re.gsub` gera um erro.
Devolve a própria correspondência para a deixares inalterada.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Sintaxe

Os espaços em branco entre as partes de um padrão são ignorados, e `--` inicia um comentário.

| Padrão | Corresponde a |
| --- | --- |
| `'text'`, `"text"` | texto literal; não há sequências de escape dentro das aspas |
| `[abc]`, `[a-z]`, `[^a-z]` | um caráter que pertence, ou não, a um conjunto |
| `.` | qualquer caráter |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | letra, algarismo, letra ou algarismo, espaço em branco, letra minúscula, letra maiúscula, pontuação, algarismo hexadecimal, caráter de controlo; uma letra maiúscula nega |
| `%nl` | uma nova linha |
| `p q` | sequência |
| `p / q` | escolha ordenada |
| `p?`, `p*`, `p+` | opcional, zero ou mais, um ou mais |
| `p^n`, `p^+n`, `p^-n` | precisamente, pelo menos, no máximo `n` |
| `&p`, `!p` | predicado positivo, predicado negativo |
| `(p)` | agrupamento |
| `name`, `<name>` | uma regra da gramática; as duas formas significam o mesmo |

Para corresponder a um caráter de aspas, envolve-o no outro tipo de aspas.

Vários hábitos dos padrões de Lua não se transpõem:

- Os parênteses apenas agrupam; usa `{ }` para capturar.
- `%` não consegue escapar a um caráter de pontuação, mesmo dentro de um conjunto.
- Não há repetição com `$` ou `-`; usa `!.` para o fim do texto de entrada.
- `^` é usado para contagens e, dentro de um conjunto, para o negar.

Num conjunto, uma classe seguida de uma letra, de um algarismo ou de `_` é lida como um nome mais longo, por isso `[%d_]` dá erro.
Coloca esses carateres antes da classe: `[_%d]`.

## Semântica das PEG

Um padrão de Lua pode devolver carateres e tentar de novo quando o resto do padrão falha.
Uma PEG não consegue voltar atrás numa escolha ou repetição que já teve sucesso.

Em `p / q`, depois de `p` ter sucesso, `q` nunca é tentado, mesmo que algo mais à frente falhe:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

A repetição também é **possessiva**: leva tudo o que consegue e não devolve nada.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Usa predicados para indicar onde uma repetição deve parar, como `(!'end' .)*`.

Um predicado antecipa sem consumir nada: `&p` tem sucesso apenas se `p` corresponder aqui, e `!p` tem sucesso apenas se `p` não corresponder.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

Não há opção para ignorar maiúsculas e minúsculas.
Escreve os dois casos, como `[Oo][Kk]`, ou passa primeiro o texto de entrada para minúsculas.

## Gramáticas

Uma gramática é uma lista de regras `name <- pattern`.
A correspondência começa na primeira regra.
As regras podem ser recursivas, por isso é fácil descrever estruturas aninhadas:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Uma regra tem de consumir algo antes de se chamar a si própria.
Uma regra como `sum <- sum '+' %d+` é **recursiva à esquerda**, e `re` rejeita-a.
Escreve-a em vez disso com repetição: `sum <- %d+ ('+' %d+)*`.

Uma string `[[...]]` termina no primeiro `]]`, por isso usa `[=[...]=]` para um padrão que contenha `]]`.

## Capturas

| Padrão | Produz |
| --- | --- |
| `{p}` | o texto correspondido por `p`, seguido de quaisquer capturas dentro dele |
| `{}` | a posição atual |
| `{\| p \|}` | uma tabela com as capturas em `p` |
| `{:name: p :}` | a captura de `p` (ou o texto correspondido, se não tiver nenhuma), guardada sob `name` na tabela envolvente |
| `{~ p ~}` | o texto correspondido por `p`, com cada captura no seu interior substituída pelo respetivo valor |
| `=name` | corresponde ao mesmo texto que o grupo `name` capturou |
| `p -> 'text'` | a string, com `%1`, `%2`, ... substituídos pelas capturas |
| `p -> number` | apenas a captura com esse número |
| `p -> {}` | uma tabela com as capturas, como `{\| p \|}` |
| `p -> name` | o resultado da função `name`, ou uma consulta se `name` for uma tabela |

### Capturas nomeadas

Os grupos nomeados constroem tabelas com chaves:

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Substituição

`{~ ~}` copia o texto correspondido, substituindo as partes capturadas:

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Retroreferências

`=name` exige o mesmo texto outra vez.
Abaixo, `! =quote .` significa "qualquer caráter que não seja a aspa de abertura":

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definições

O segundo argumento de `re.compile` é uma tabela de valores que a gramática pode nomear.
`re.match` não recebe uma, por isso compila primeiro.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Um nome depois de `%` também vem desta tabela, por isso podes reutilizar um padrão compilado:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Capturas em tempo de correspondência

`p => name` chama a função **durante a correspondência**, como `name(subject, position, ...)`.
`position` fica logo a seguir ao texto correspondido por `p`, e `...` são as suas capturas, ou a correspondência completa se não tiver nenhuma.
Devolver `true` aceita a correspondência, e `false` ou `nil` rejeita-a.
As capturas de `p` não são devolvidas por `match`:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Acumulação

`p >> name` combina capturas da esquerda para a direita.
Segue uma captura anterior, que é o valor inicial.
A função é chamada com o valor acumulado até ao momento e as capturas de `p`, e o resultado passa a ser o novo valor:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Quando usar o quê

Os padrões de Lua chegam para encontrar ou substituir formas simples e não precisam de biblioteca.
Recorre a `re` quando precisares de alternativas, grupos repetidos, antecipação ou aninhamento.
Para construir padrões a partir de valores MoonScript em vez de texto, usa a biblioteca LPeg subjacente.
