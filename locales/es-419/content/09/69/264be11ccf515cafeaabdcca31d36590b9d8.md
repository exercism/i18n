# Introducción

Un string (una cadena) es una secuencia de **bytes**.
Para las letras comunes del inglés, un byte es un carácter.
La mayoría de los demás caracteres, como `é`, `世` o `🌙`, ocupan más de un byte.

## Bytes y puntos de código

Unicode le asigna a cada carácter un número, llamado su **punto de código**.
`A` es 65, `é` es 233 y `世` es 19990.

**UTF-8** es la forma habitual de guardar esos números como bytes.
Cada punto de código ocupa entre uno y cuatro bytes.

El operador `#` y los métodos de string que ya conoces trabajan con bytes, no con caracteres:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse` tiene el mismo problema: invierte los bytes, lo que desordena cualquier carácter de varios bytes.

## La biblioteca `utf8`

La biblioteca `utf8` integrada en Lua trabaja con puntos de código.

`utf8.len` los cuenta:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Si el string no es UTF-8 válido (por ejemplo, si un carácter quedó partido a la mitad), `utf8.len` devuelve `nil`.

## Convertir entre caracteres y números

`utf8.codepoint text` devuelve el punto de código del primer carácter.
Para leer otro carácter, pasa como segundo argumento la posición del byte donde empieza.
`utf8.char` hace lo contrario: convierte uno o más números en un string:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Recorrer cada carácter

`utf8.codes` se usa en un bucle `for`.
En cada vuelta entrega dos valores: la posición del byte donde empieza un carácter y su punto de código:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Usa `utf8.char code` para convertir cada número de vuelta en un carácter.
Si no necesitas la posición, llámala `_`.

## Encontrar los bytes de un carácter

Para cortar un string por caracteres, necesitas saber qué bytes ocupa cada carácter.
`utf8.offset text, n` devuelve dos números: las posiciones del primer y del último byte del carácter número `n`.
Una función de MoonScript puede devolver más de un valor.
Para quedarte con ambos, escribe dos nombres de variable, separados por una coma, a la izquierda del `=`:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Un `n` negativo cuenta desde el final, así que `-1` es el último carácter.

Para tomar varios caracteres, usa el inicio del primero y el final del último:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Si pones solo una variable, como con `start`, obtienes únicamente el primer número.

Si `n` es uno más que el número de caracteres, `utf8.offset` igual devuelve un número: la posición justo después del final del string.
Si `n` es mayor que eso, devuelve `nil`.
Para comprobar que el carácter `n` realmente existe, compara `n` con `utf8.len text`.
