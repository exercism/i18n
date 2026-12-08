# Comillas y sustitución

Toda la sintaxis de Tcl se rige por un pequeño conjunto de 12 reglas conocido como el [**Dodekalogue**][dodekalogue].
La mayoría de los lenguajes usa reglas de sintaxis distintas para las palabras clave, los operadores y los literales de string.
Tcl, en cambio, analiza cada script en comandos formados por palabras, aplica las reglas de comillas y sustitución a esas palabras en una única pasada de izquierda a derecha y pasa las palabras resultantes a cada comando.

## Palabras y límites de las comillas

Por defecto, los espacios en blanco (espacios y tabulaciones) separan palabras, y los saltos de línea o los puntos y coma (`;`) separan comandos.
Para incluir espacios, saltos de línea o puntos y coma dentro de una misma palabra, tienes que entrecomillarla con llaves `{}` o con comillas dobles `""`.

Una regla crucial de Tcl es que las comillas y las llaves solo surten efecto cuando aparecen como **primer carácter** de una palabra.
Si `"` o `{` aparecen en medio de una palabra, Tcl los trata como caracteres literales normales:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Llaves (`{}`): agrupación diferida y literal

Las llaves agrupan todo hasta la llave de cierre correspondiente en una sola palabra, sin realizar sustitución de variables, de comandos ni de barras invertidas:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

Las llaves anidadas dentro de `{...}` se rastrean y se conservan como parte del valor, y por eso los cuerpos de los procedimientos, los bloques `if` y las expresiones `expr` van envueltos en llaves.
Como Tcl cuenta el anidamiento de llaves incluso dentro de `{...}`, cualquier llave literal desequilibrada dentro de una palabra entre llaves tiene que escaparse con una barra invertida (`\{` o `\}`).

La única excepción a «no hay sustitución dentro de las llaves» es la **barra invertida seguida de salto de línea** (`\` justo al final de una línea): Tcl sustituye la barra invertida, el salto de línea y los espacios o tabulaciones iniciales de la línea siguiente por un único espacio, incluso dentro de llaves.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Comillas dobles (`""`): agrupar con sustitución

Las comillas dobles agrupan todo hasta la comilla de cierre correspondiente en una sola palabra, incluidos los espacios, los saltos de línea y los puntos y coma.
A diferencia de las llaves, las comillas dobles permiten la sustitución de variables (`$`), la sustitución de comandos (`[...]`) y la sustitución de barras invertidas (`\`) dentro de la palabra:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

Tu número de versión exacto puede variar según la instalación de Tcl.

## Sustitución de variables (`$`)

Cuando Tcl se encuentra con `$`, lee el nombre de la variable y sustituye su valor.
Hay dos formas:

- `$name`: lee una variable formada por letras ASCII, dígitos y guiones bajos.
- `${name}`: lee una variable cuyo nombre contiene caracteres fuera de `[A-Za-z0-9_]`, o separa el nombre de los caracteres adyacentes.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Sustitución de comandos (`[...]`)

Los corchetes `[...]` invocan un script de Tcl anidado y sustituyen la expresión entre corchetes por el valor devuelto de su último comando:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

Las sustituciones de comandos pueden anidarse unas dentro de otras y no crean nuevos límites de palabra:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Una sustitución de comandos usada como palabra completa siempre es exactamente un argumento, aunque su resultado contenga espacios:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Sustitución de barras invertidas (`\`)

Una barra invertida `\` desactiva el significado especial del carácter siguiente o produce un carácter de control o Unicode.
Entre las secuencias de escape habituales están:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: caracteres especiales literales.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: caracteres de control estándar.
- `\xHH`: carácter hexadecimal de 2 dígitos.
- `\uHHHH` y `\UHHHHHHHH`: puntos de código Unicode de 4 y 8 dígitos (Tcl 9 admite sin problemas las secuencias de escape Unicode completas).
- `\` seguida de un salto de línea: continuación de línea; reduce la barra invertida, el salto de línea y la sangría inicial de la línea siguiente a un único espacio.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Evaluación en una única pasada (sin reanálisis)

Tcl realiza las sustituciones en una **única pasada** de izquierda a derecha.
El resultado de una sustitución de variable o de comando nunca se vuelve a analizar en busca de más `$`, `[...]` ni caracteres que dividan palabras:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Como Tcl no vuelve a dividir en espacios los valores sustituidos, una variable que contiene espacios sigue siendo un único argumento cuando se pasa a un comando:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Trampas habituales

- **Poner comillas o llaves en medio de una palabra**: `set x hello"world"` conserva las comillas como caracteres literales; pon comillas alrededor de la palabra entera (`"helloworld"`).
- **Olvidar `\` delante de un `$` o un `[` literales dentro de comillas dobles**: usa llaves `{...}` cuando no haga falta ninguna sustitución, o escapa con `\$` y `\[` dentro de `"..."`.
- **Llaves desequilibradas en los comentarios dentro de cuerpos de `proc`**: como el cuerpo de un `proc` es una palabra entre llaves, una `{` o una `}` sin pareja, aunque esté dentro de un comentario `#`, rompe el análisis salvo que se escape.

  ~~~~exercism/caution
  Este es un error muy frecuente.
  
  A diferencia de la mayoría de los lenguajes, Tcl no reconoce los comentarios mientras busca el final de una palabra entre llaves.
  Solo cuenta llaves, así que el texto de un comentario se trata como cualquier otro texto.
  Los comentarios solo se reconocen más tarde, cuando el cuerpo se evalúa como script.
  Las llaves equilibradas en un comentario son inofensivas, pero una sin pareja descuadra el recuento:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Una `}` sin pareja termina el cuerpo antes de tiempo, así que el resto del cuerpo previsto se ejecuta como comandos de nivel superior.
  Evita el problema equilibrando las llaves o escapándolas (`\{`, `\}`) en el comentario.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
