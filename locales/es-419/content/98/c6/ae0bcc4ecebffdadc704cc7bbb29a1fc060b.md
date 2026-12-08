# Entrecomillado y sustitución

Toda la sintaxis de Tcl se rige por un pequeño conjunto de 12 reglas conocido como el [**Dodekalogue**][dodekalogue].
La mayoría de los lenguajes usa reglas de sintaxis separadas para las palabras clave, los operadores y los literales de string.
Tcl, en cambio, descompone cada script en comandos formados por palabras, aplica el entrecomillado y la sustitución a esas palabras en una sola pasada de izquierda a derecha y pasa las palabras resultantes a cada comando.

## Palabras y límites del entrecomillado

De forma predeterminada, los espacios en blanco (espacios y tabulaciones) separan las palabras, y los saltos de línea o los puntos y coma (`;`) separan los comandos.
Para incluir espacios, saltos de línea o puntos y coma dentro de una misma palabra, tienes que delimitarla con llaves `{}` o comillas dobles `""`.

Una regla crucial de Tcl es que las comillas y las llaves solo surten efecto cuando aparecen como el **primer carácter** de una palabra.
Si `"` o `{` aparece en medio de una palabra, Tcl lo trata como un carácter literal normal:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Llaves (`{}`): agrupación diferida y literal

Las llaves agrupan todo hasta la llave de cierre correspondiente en una sola palabra sin realizar sustitución de variables, de comandos ni de barra invertida:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

Las llaves anidadas dentro de `{...}` se rastrean y se conservan como parte del valor, y por eso los cuerpos de procedimientos, los bloques `if` y las expresiones `expr` se envuelven en llaves.
Como Tcl cuenta el anidamiento de llaves incluso dentro de `{...}`, cualquier llave literal no balanceada dentro de una palabra entre llaves se debe escapar con una barra invertida (`\{` o `\}`).

La única excepción a «no hay sustitución dentro de llaves» es el **salto de línea con barra invertida** (`\` justo al final de una línea): Tcl reemplaza la barra invertida, el salto de línea y cualquier espacio o tabulación inicial de la línea siguiente por un solo espacio, incluso dentro de llaves.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Comillas dobles (`""`): agrupación con sustitución

Las comillas dobles agrupan todo hasta la comilla de cierre correspondiente en una sola palabra, incluidos los espacios, los saltos de línea y los puntos y coma.
A diferencia de las llaves, las comillas dobles permiten la sustitución de variables (`$`), la sustitución de comandos (`[...]`) y la sustitución de barra invertida (`\`) dentro de la palabra:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

Tu número de versión exacto puede variar según la instalación de Tcl.

## Sustitución de variables (`$`)

Cuando Tcl encuentra `$`, lee el nombre de la variable y sustituye su valor.
Hay dos formas:

- `$name`: Lee una variable formada por letras ASCII, dígitos y guiones bajos.
- `${name}`: Lee una variable cuyo nombre contiene caracteres fuera de `[A-Za-z0-9_]`, o separa el nombre de los caracteres adyacentes.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Sustitución de comandos (`[...]`)

Los corchetes `[...]` invocan un script de Tcl anidado y sustituyen la expresión entre corchetes por el valor de retorno de su último comando:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

Las sustituciones de comandos se pueden anidar unas dentro de otras y no crean nuevos límites de palabra:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Una sustitución de comandos usada como una palabra completa siempre es exactamente un argumento, incluso cuando su resultado contiene espacios:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Sustitución de barra invertida (`\`)

Una barra invertida `\` desactiva el significado especial del siguiente carácter o produce un carácter de control o Unicode.
Los escapes comunes son:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: Caracteres especiales literales.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: Caracteres de control estándar.
- `\xHH`: Carácter hexadecimal de 2 dígitos.
- `\uHHHH` y `\UHHHHHHHH`: Puntos de código Unicode de 4 y 8 dígitos (Tcl 9 admite escapes Unicode completos sin problemas).
- `\` seguida de un salto de línea: continuación de línea. Convierte la barra invertida, el salto de línea y la indentación inicial de la línea siguiente en un solo espacio.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Evaluación en una sola pasada (sin reescaneo)

Tcl realiza las sustituciones en una **sola pasada** de izquierda a derecha.
El resultado de una sustitución de variable o de comando nunca se vuelve a escanear en busca de más `$`, `[...]` o caracteres que dividan palabras:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Como Tcl no vuelve a dividir por espacios los valores sustituidos, una variable que contiene espacios sigue siendo un solo argumento cuando se pasa a un comando:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Trampas comunes

- **Poner comillas o llaves en medio de una palabra**: `set x hello"world"` conserva las comillas como caracteres literales; pon comillas alrededor de toda la palabra (`"helloworld"`).
- **Olvidar `\` antes de un `$` o `[` literal dentro de comillas dobles**: usa llaves `{...}` cuando no necesites sustitución, o escapa con `\$` y `\[` dentro de `"..."`.
- **Llaves no balanceadas en comentarios dentro de cuerpos `proc`**: como el cuerpo de un `proc` es una palabra entre llaves, una `{` o `}` sin pareja, incluso dentro de un comentario `#`, rompe el análisis a menos que se escape.

  ~~~~exercism/caution
  Este es un error que se comete con frecuencia.
  
  A diferencia de la mayoría de los lenguajes, Tcl no reconoce los comentarios mientras busca el final de una palabra entre llaves.
  Solo cuenta llaves, así que el texto de un comentario se trata como cualquier otro texto.
  Los comentarios solo se reconocen más tarde, cuando el cuerpo se evalúa como un script.
  Las llaves balanceadas en un comentario son inofensivas, pero una sin pareja desvía la cuenta:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Una `}` sin pareja termina el cuerpo antes de tiempo, así que el resto del cuerpo previsto se ejecuta como comandos de nivel superior.
  Evita el problema balanceando las llaves o escapándolas (`\{`, `\}`) en el comentario.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
