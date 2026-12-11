# Introdução

Uma string é uma sequência de **bytes**.
Para as letras simples do inglês, um byte corresponde a um caráter.
A maioria dos outros carateres, como `é`, `世` ou `🌙`, ocupa mais do que um byte.

## Bytes e pontos de código

O Unicode atribui a cada caráter um número, a que se chama **ponto de código**.
`A` é 65, `é` é 233 e `世` é 19990.

O **UTF-8** é a forma habitual de guardar esses números como bytes.
Cada ponto de código ocupa entre um e quatro bytes.

O operador `#` e os métodos de string que já conheces trabalham com bytes, não com carateres:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

O `reverse` tem o mesmo problema: inverte os bytes, o que baralha qualquer caráter com vários bytes.

## A biblioteca `utf8`

A biblioteca `utf8` integrada no Lua trabalha com pontos de código.

O `utf8.len` conta-os:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Se a string não for UTF-8 válido (por exemplo, se um caráter tiver sido cortado ao meio), o `utf8.len` devolve `nil`.

## Converter entre carateres e números

`utf8.codepoint text` dá o ponto de código do primeiro caráter.
Para leres outro caráter, passa como segundo argumento a posição do byte onde ele começa.
`utf8.char` faz o contrário: transforma um ou mais números numa string:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Percorrer todos os carateres

O `utf8.codes` usa-se num ciclo `for`.
A cada iteração, dá dois valores: a posição do byte onde o caráter começa e o respetivo ponto de código:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Usa `utf8.char code` para transformar cada número novamente num caráter.
Se não precisares da posição, dá-lhe o nome `_`.

## Encontrar os bytes de um caráter

Para cortares uma string por carateres, tens de saber que bytes ocupa cada caráter.
`utf8.offset text, n` devolve dois números: as posições do primeiro e do último byte do caráter número `n`.
Uma função MoonScript pode devolver mais do que um valor.
Para ficares com os dois, escreve dois nomes de variáveis, separados por uma vírgula, à esquerda do `=`:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Um `n` negativo conta a partir do fim, por isso `-1` é o último caráter.

Para obteres vários carateres, usa o início do primeiro e o fim do último:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Se indicares apenas uma variável, como acontece com `start`, obténs só o primeiro número.

Se `n` for mais um do que o número de carateres, o `utf8.offset` continua a devolver um número: a posição imediatamente a seguir ao fim da string.
Se `n` for maior do que isso, devolve `nil`.
Para verificares se o caráter `n` existe mesmo, compara `n` com `utf8.len text`.
