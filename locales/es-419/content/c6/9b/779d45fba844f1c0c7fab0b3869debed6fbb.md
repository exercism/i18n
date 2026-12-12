# Acerca de

El módulo `re` reconoce **gramáticas de expresiones de análisis** (Parsing Expression Grammars, PEG) escritas como texto.
Está construido sobre la biblioteca LPeg y se carga con `require 're'`.
Las PEG pueden hacer cosas que los patrones de Lua no pueden: elegir entre alternativas, repetir grupos, mirar hacia adelante y hacer coincidir estructuras anidadas.

## Funciones

| Función | Resultado |
| --- | --- |
| `re.match subject, pattern, init` | para una coincidencia que empieza en `init` (1 por defecto): las capturas o, si no hay capturas, la posición después de la coincidencia |
| `re.find subject, pattern, init` | las posiciones de inicio y fin de la primera coincidencia en cualquier punto a partir de `init`; no se devuelven las capturas |
| `re.gsub subject, pattern, repl` | el sujeto con todas las coincidencias reemplazadas |
| `re.compile pattern, defs` | un objeto de patrón reutilizable |

`match` y `find` devuelven `nil` cuando fallan.
`match` está **anclado**: solo intenta en la posición inicial.
El patrón no tiene que consumir todo el sujeto, así que termínalo con `!.` cuando deba hacerlo.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

El argumento `repl` de `re.gsub` puede ser un string, una tabla o una función.
En un string, `%1` representa la primera captura y `%0` la coincidencia completa; usa `%0` cuando el patrón no tiene capturas.
En una tabla se busca con la primera captura o con la coincidencia completa, y un resultado `nil` deja la coincidencia sin cambios.
A diferencia de `string.gsub`, una función no debe devolver `nil` ni `false`, y una tabla no debe contener `false`; de lo contrario, `re.gsub` lanza un error.
Devuelve la coincidencia misma para dejarla sin cambios.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Sintaxis

Los espacios en blanco entre las partes de un patrón se ignoran, y `--` inicia un comentario.

| Patrón | Coincide con |
| --- | --- |
| `'text'`, `"text"` | texto literal; no hay secuencias de escape dentro de las comillas |
| `[abc]`, `[a-z]`, `[^a-z]` | un carácter que está, o no está, en un conjunto |
| `.` | cualquier carácter |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | letra, dígito, letra o dígito, espacio en blanco, minúscula, mayúscula, puntuación, dígito hexadecimal, carácter de control; una letra mayúscula niega |
| `%nl` | un salto de línea |
| `p q` | secuencia |
| `p / q` | elección ordenada |
| `p?`, `p*`, `p+` | opcional, cero o más, uno o más |
| `p^n`, `p^+n`, `p^-n` | exactamente, al menos, como máximo `n` |
| `&p`, `!p` | predicado afirmativo, predicado negativo |
| `(p)` | agrupación |
| `name`, `<name>` | una regla de la gramática; las dos formas significan lo mismo |

Para hacer coincidir un carácter de comilla, enciérralo entre el otro tipo de comilla.

Varias costumbres de los patrones de Lua no se trasladan:

- Los paréntesis solo agrupan; usa `{ }` para capturar.
- `%` no puede escapar un carácter de puntuación, ni siquiera dentro de un conjunto.
- No existe la repetición con `$` ni con `-`; usa `!.` para el final del sujeto.
- `^` se usa para los conteos y, dentro de un conjunto, para negarlo.

Dentro de un conjunto, una clase seguida de una letra, un dígito o `_` se lee como un nombre más largo, así que `[%d_]` es un error.
Pon esos caracteres antes de la clase: `[_%d]`.

## Semántica de las PEG

Un patrón de Lua puede devolver caracteres y volver a intentarlo cuando falla el resto del patrón.
Una PEG no puede volver a una elección o a una repetición que ya tuvo éxito.

En `p / q`, una vez que `p` tiene éxito, nunca se prueba `q`, aunque algo posterior falle:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

La repetición también es **posesiva**: toma todo lo que puede y no devuelve nada.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Usa predicados para indicar dónde debe detenerse una repetición, por ejemplo `(!'end' .)*`.

Un predicado mira hacia adelante sin consumir nada: `&p` tiene éxito solo si `p` coincide aquí, y `!p` tiene éxito solo si `p` no coincide.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

No hay ninguna opción para ignorar mayúsculas y minúsculas.
Escribe ambos casos, por ejemplo `[Oo][Kk]`, o convierte el sujeto a minúsculas primero.

## Gramáticas

Una gramática es una lista de reglas `name <- pattern`.
La coincidencia empieza con la primera regla.
Las reglas pueden ser recursivas, así que las estructuras anidadas son fáciles de describir:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Una regla debe consumir algo antes de llamarse a sí misma.
Una regla como `sum <- sum '+' %d+` es **recursiva por la izquierda**, y `re` la rechaza.
Escríbela con repetición: `sum <- %d+ ('+' %d+)*`.

Un string `[[...]]` termina en el primer `]]`, así que usa `[=[...]=]` para un patrón que contenga `]]`.

## Capturas

| Patrón | Produce |
| --- | --- |
| `{p}` | el texto que coincide con `p`, seguido de las capturas que haya dentro |
| `{}` | la posición actual |
| `{\| p \|}` | una tabla con las capturas de `p` |
| `{:name: p :}` | la captura de `p` (o el texto coincidente si no tiene capturas), guardada bajo `name` en la tabla que la contiene |
| `{~ p ~}` | el texto que coincide con `p`, con cada captura interna reemplazada por su valor |
| `=name` | coincide con el mismo texto que capturó el grupo `name` |
| `p -> 'text'` | el string, con `%1`, `%2`, ... reemplazados por las capturas |
| `p -> number` | solo la captura con ese número |
| `p -> {}` | una tabla con las capturas, como `{\| p \|}` |
| `p -> name` | el resultado de la función `name`, o una búsqueda si `name` es una tabla |

### Capturas con nombre

Los grupos con nombre construyen tablas con claves:

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Sustitución

`{~ ~}` copia el texto coincidente y reemplaza las partes capturadas:

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Referencias inversas

`=name` exige el mismo texto otra vez.
Abajo, `! =quote .` significa «cualquier carácter que no sea la comilla de apertura»:

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definiciones

El segundo argumento de `re.compile` es una tabla de valores que la gramática puede nombrar.
`re.match` no acepta uno, así que compila primero.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Un nombre después de `%` también proviene de esta tabla, así que puedes reutilizar un patrón compilado:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Capturas en tiempo de coincidencia

`p => name` llama a la función **durante la coincidencia**, como `name(subject, position, ...)`.
`position` queda justo después del texto que coincide con `p`, y `...` son sus capturas, o la coincidencia completa si no tiene ninguna.
Devolver `true` acepta la coincidencia, y `false` o `nil` la rechaza.
`match` no devuelve las capturas de `p`:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Acumulación

`p >> name` combina las capturas de izquierda a derecha.
Va después de una captura anterior, que es el valor inicial.
La función se llama con el valor acumulado hasta ese momento y las capturas de `p`, y su resultado pasa a ser el nuevo valor:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Cuándo usar qué

Los patrones de Lua bastan para encontrar o reemplazar formas simples y no necesitan ninguna biblioteca.
Recurre a `re` cuando necesites alternativas, grupos repetidos, mirar hacia adelante o anidamiento.
Para construir patrones a partir de valores de MoonScript en lugar de texto, usa la biblioteca LPeg subyacente.
