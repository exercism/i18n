# Sobre

O módulo `re` corresponde a **Parsing Expression Grammars** (PEGs) escritas como texto.
É construído sobre a biblioteca LPeg e carregado com `require 're'`.
As PEGs fazem coisas que os padrões de Lua não fazem: escolher entre alternativas, repetir grupos, olhar à frente e corresponder a estruturas aninhadas.

## Funções

| Função | Resultado |
| --- | --- |
| `re.match subject, pattern, init` | para uma correspondência que começa em `init` (padrão 1): as capturas ou, sem capturas, a posição depois da correspondência |
| `re.find subject, pattern, init` | as posições de início e fim da primeira correspondência a partir de `init`; as capturas não são retornadas |
| `re.gsub subject, pattern, repl` | o texto com todas as correspondências substituídas |
| `re.compile pattern, defs` | um objeto de padrão reutilizável |

`match` e `find` retornam `nil` em caso de falha.
`match` é **ancorado**: só tenta na posição inicial.
O padrão não precisa consumir todo o texto, então termine com `!.` quando isso for necessário.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

O argumento `repl` de `re.gsub` pode ser uma string, uma tabela ou uma função.
Em uma string, `%1` representa a primeira captura e `%0` a correspondência inteira; use `%0` quando o padrão não tiver capturas.
Uma tabela é consultada com a primeira captura, ou com a correspondência inteira, e um resultado `nil` deixa a correspondência inalterada.
Diferente de `string.gsub`, uma função não pode retornar `nil` ou `false`, e uma tabela não pode conter `false`, senão `re.gsub` gera um erro.
Retorne a própria correspondência para deixá-la inalterada.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Sintaxe

Espaços em branco entre as partes de um padrão são ignorados, e `--` inicia um comentário.

| Padrão | Corresponde a |
| --- | --- |
| `'text'`, `"text"` | texto literal; não há sequências de escape dentro das aspas |
| `[abc]`, `[a-z]`, `[^a-z]` | um caractere que está, ou não está, em um conjunto |
| `.` | qualquer caractere |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | letra, dígito, letra ou dígito, espaço em branco, minúscula, maiúscula, pontuação, dígito hexadecimal, caractere de controle; uma letra maiúscula nega |
| `%nl` | uma quebra de linha |
| `p q` | sequência |
| `p / q` | escolha ordenada |
| `p?`, `p*`, `p+` | opcional, zero ou mais, um ou mais |
| `p^n`, `p^+n`, `p^-n` | exatamente, pelo menos, no máximo `n` |
| `&p`, `!p` | predicado positivo, predicado negativo |
| `(p)` | agrupamento |
| `name`, `<name>` | uma regra da gramática; as duas formas significam a mesma coisa |

Para corresponder a um caractere de aspas, envolva-o no outro tipo de aspas.

Alguns hábitos dos padrões de Lua não valem aqui:

- Os parênteses só agrupam; use `{ }` para capturar.
- `%` não consegue escapar um caractere de pontuação, nem dentro de um conjunto.
- Não existe a repetição com `$` ou `-`; use `!.` para o fim do texto.
- `^` é usado para contagens e, dentro de um conjunto, para negá-lo.

Em um conjunto, uma classe seguida de uma letra, dígito ou `_` é lida como um nome mais longo, então `[%d_]` é um erro.
Coloque esses caracteres antes da classe: `[_%d]`.

## Semântica das PEGs

Um padrão de Lua pode devolver caracteres e tentar de novo quando o resto do padrão falha.
Uma PEG não consegue voltar a uma escolha ou repetição que já teve sucesso.

Em `p / q`, depois que `p` tem sucesso, `q` nunca é tentado, mesmo que algo mais adiante falhe:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

A repetição também é **possessiva**: pega tudo o que pode e não devolve nada.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Use predicados para dizer onde uma repetição deve parar, como em `(!'end' .)*`.

Um predicado olha à frente sem consumir nada: `&p` tem sucesso só se `p` corresponder aqui, e `!p` tem sucesso só se `p` não corresponder.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

Não há opção para ignorar maiúsculas e minúsculas.
Escreva as duas grafias, como em `[Oo][Kk]`, ou converta o texto para minúsculas antes.

## Gramáticas

Uma gramática é uma lista de regras `name <- pattern`.
A correspondência começa pela primeira regra.
As regras podem ser recursivas, então estruturas aninhadas são fáceis de descrever:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Uma regra precisa consumir algo antes de chamar a si mesma.
Uma regra como `sum <- sum '+' %d+` é **recursiva à esquerda**, e `re` a rejeita.
Escreva-a com repetição: `sum <- %d+ ('+' %d+)*`.

Uma string `[[...]]` termina no primeiro `]]`, então use `[=[...]=]` para um padrão que contenha `]]`.

## Capturas

| Padrão | Produz |
| --- | --- |
| `{p}` | o texto correspondido por `p`, seguido de quaisquer capturas dentro dele |
| `{}` | a posição atual |
| `{\| p \|}` | uma tabela com as capturas de `p` |
| `{:name: p :}` | a captura de `p` (ou o texto correspondido, se não houver captura), guardada em `name` na tabela que a contém |
| `{~ p ~}` | o texto correspondido por `p`, com cada captura interna substituída pelo seu valor |
| `=name` | corresponde ao mesmo texto que o grupo `name` capturou |
| `p -> 'text'` | a string, com `%1`, `%2`, ... substituídos pelas capturas |
| `p -> number` | apenas a captura com esse número |
| `p -> {}` | uma tabela com as capturas, como `{\| p \|}` |
| `p -> name` | o resultado da função `name` ou uma consulta, se `name` for uma tabela |

### Capturas nomeadas

Grupos nomeados constroem tabelas com chaves:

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

`=name` exige o mesmo texto de novo.
Abaixo, `! =quote .` significa "qualquer caractere que não seja a aspa de abertura":

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definições

O segundo argumento de `re.compile` é uma tabela de valores que a gramática pode nomear.
`re.match` não recebe uma, então compile antes.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Um nome depois de `%` também vem dessa tabela, então você pode reutilizar um padrão compilado:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Capturas em tempo de correspondência

`p => name` chama a função **durante a correspondência**, como `name(subject, position, ...)`.
`position` fica logo depois do texto correspondido por `p`, e `...` são as capturas de `p`, ou a correspondência inteira se não houver capturas.
Retornar `true` aceita a correspondência, e `false` ou `nil` a rejeita.
As capturas de `p` não são retornadas por `match`:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Acumulação

`p >> name` combina capturas da esquerda para a direita.
Vem depois de uma captura anterior, que é o valor inicial.
A função é chamada com o valor acumulado até então e as capturas de `p`, e o resultado dela se torna o novo valor:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Quando usar cada um

Os padrões de Lua bastam para encontrar ou substituir formas simples e não precisam de biblioteca.
Recorra a `re` quando precisar de alternativas, grupos repetidos, olhar à frente ou aninhamento.
Para construir padrões a partir de valores de MoonScript em vez de texto, use a biblioteca LPeg por baixo.
