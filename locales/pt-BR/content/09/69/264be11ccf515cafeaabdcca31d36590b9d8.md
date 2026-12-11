# Introdução

Uma string é uma sequência de **bytes**.
Para as letras comuns do inglês, um byte equivale a um caractere.
A maioria dos outros caracteres, como `é`, `世` ou `🌙`, ocupa mais de um byte.

## Bytes e pontos de código

O Unicode dá a cada caractere um número, chamado de **ponto de código**.
`A` é 65, `é` é 233 e `世` é 19990.

**UTF-8** é a forma usual de armazenar esses números como bytes.
Cada ponto de código ocupa entre um e quatro bytes.

O operador `#` e os métodos de string que você já conhece trabalham com bytes, não com caracteres:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse` tem o mesmo problema: ele inverte os bytes, o que embaralha qualquer caractere com mais de um byte.

## A biblioteca `utf8`

A biblioteca `utf8`, embutida no Lua, trabalha com pontos de código.

`utf8.len` conta esses pontos:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Se a string não for um UTF-8 válido (por exemplo, se um caractere foi cortado ao meio), `utf8.len` retorna `nil`.

## Convertendo entre caracteres e números

`utf8.codepoint text` retorna o ponto de código do primeiro caractere.
Para ler outro caractere, passe como segundo argumento a posição em bytes onde ele começa.
`utf8.char` faz o contrário: transforma um ou mais números em uma string:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Percorrendo cada caractere

`utf8.codes` é usado em um laço `for`.
A cada iteração, ele fornece dois valores: a posição em bytes onde o caractere começa e o ponto de código dele:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Use `utf8.char code` para transformar cada número de volta em um caractere.
Se você não precisa da posição, dê a ela o nome `_`.

## Descobrindo os bytes de um caractere

Para fatiar uma string por caracteres, você precisa saber quais bytes cada caractere ocupa.
`utf8.offset text, n` retorna dois números: as posições do primeiro e do último byte do n-ésimo caractere.
Uma função MoonScript pode retornar mais de um valor.
Para guardar os dois, escreva dois nomes de variável separados por vírgula à esquerda do `=`:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Um `n` negativo conta a partir do fim, então `-1` é o último caractere.

Para pegar vários caracteres, use o início do primeiro e o fim do último:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Se você listar apenas uma variável, como em `start`, recebe só o primeiro número.

Se `n` for uma unidade maior que o número de caracteres, `utf8.offset` ainda retorna um número: a posição logo depois do fim da string.
Se `n` for maior que isso, retorna `nil`.
Para verificar se o caractere `n` realmente existe, compare `n` com `utf8.len text`.
