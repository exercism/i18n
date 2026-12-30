# Introducción

## Expansión de parámetros

La _expansión de parámetros_ es lo que ocurre cuando bash reemplaza `$name` por un valor.
Escrita con llaves, `${name...}`, también puede cambiar el valor al expandirlo.

Imagina que tienes una variable que guarda un nombre de archivo, como `/home/alice/report.txt`, y solo quieres el nombre base, `report.txt`.
O tal vez quieras cambiar `.txt` por `.bak` para hacer un respaldo.
Quizás quieras usar un valor predeterminado cuando a un script no se le da ningún argumento.
Podrías recurrir a otro programa para modificar el string, pero bash puede hacer todo esto por sí mismo como parte de la expansión de parámetros.

Algunas de estas formas te pueden resultar familiares por la sección [Variables][variables].

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

La mayoría de las expansiones de parámetros dejan la variable intacta.
Solo afectan lo que produce la expansión.
Para conservar el resultado, asígnalo a una variable.

La mayoría de estas formas también funcionan en parámetros posicionales, como `${1%.txt}`.

### Longitud

`${#name}` es el número de caracteres del valor.
Es diferente de `$#`, el número de argumentos.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
Lo que cuenta como carácter depende de tu _locale_, la configuración de idioma de tu sistema.
En un locale UTF-8, `é` es un carácter.
En el locale `C`, bash cuenta bytes, y `é` ocupa dos.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Algunos símbolos que parecen un solo carácter, como un emoji de bandera, en realidad son varios caracteres unidos, y se cuenta cada uno.
La expansión de subcadenas cuenta de la misma manera.
~~~~

### Subcadenas

`${name:offset:length}` toma `length` caracteres del valor almacenado en `name`, comenzando en la posición `offset`.
El primer carácter está en la posición 0.
Sin una longitud, obtienes todo hasta el final.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Un desplazamiento negativo cuenta desde el final del valor.
Ya sea que el desplazamiento sea positivo o negativo, si se pasa más allá del valor, el resultado está vacío.
Escribe un espacio antes del signo menos, porque `:-` significa otra cosa, como veremos más abajo.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Eliminar un prefijo o un sufijo

Estas expansiones eliminan texto que coincide con un patrón desde un extremo del valor.
Los patrones son los patrones glob que conociste en [Expansión de nombres de archivo][glob] y que usaste en [Condicionales][conditionals]: `*`, `?` y `[...]`.
Aquí coinciden con el valor, no con nombres de archivo.

| Expansión          | Elimina                         |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | la coincidencia más corta al inicio |
| `${name##pattern}` | la coincidencia más larga al inicio |
| `${name%pattern}`  | la coincidencia más corta al final  |
| `${name%%pattern}` | la coincidencia más larga al final  |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Para recordar cuál es cuál: en un teclado de Estados Unidos, `#` está a la izquierda de `%`, y `#` funciona en el extremo izquierdo del valor.
Un símbolo duplicado elimina más.

El patrón debe coincidir justo al inicio (o justo al final) del valor.
Si no coincide, no se elimina nada.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Puedes usar estas formas para obtener el directorio o la extensión de una ruta.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Si el valor no tiene `/` ni `.`, el patrón no coincide y recuperas el valor completo.

Un uso común es dividir un valor usando un separador.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

No necesitas comillas en el lado derecho de una asignación: bash no divide el valor en palabras ahí.
Si el valor no tiene `=`, no se elimina nada y tanto `key` como `value` reciben el string completo.

### Búsqueda y reemplazo

`${name/pattern/replacement}` reemplaza la primera coincidencia del patrón.
`${name//pattern/replacement}` reemplaza todas las coincidencias.
La búsqueda y reemplazo es *codiciosa*: cada coincidencia es lo más larga posible.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Sin un reemplazo, las coincidencias se eliminan.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Empieza el patrón con `#` para que coincida solo al inicio del valor, o con `%` para que coincida solo al final.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Para que coincida con un `/`, escribe una barra invertida antes.
Una barra invertida también hace que `*` o `?` coincidan literalmente.
En búsqueda y reemplazo, escribe `\#` o `\%` para que coincida con un `#` o `%` literal al inicio de un patrón.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
En bash 5.2 y posteriores, `&` en el reemplazo representa el texto coincidente, incluso cuando toda la expansión está entre comillas dobles.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Para obtener un `&` literal, escribe una barra invertida antes.
Los consejos y ejemplos de esta nota son para bash 5.2 y posteriores: las versiones anteriores pueden conservar la barra invertida o las comillas en el resultado.

Esto también aplica a un `&` que viene de una variable.
Pon comillas alrededor de esa variable para usar su valor tal cual.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Comillas y patrones

Pon comillas dobles alrededor de toda la expansión, como lo harías con una variable simple.
El patrón dentro sigue funcionando como patrón.

Si el patrón viene de una variable, `*`, `?` y `[...]` en el valor de la variable actúan como comodines.
Pon comillas alrededor de esa variable para que su valor coincida literalmente.
En este ejemplo, el `***` sin comillas coincide con cualquier texto, así que se elimina toda la línea.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Valores predeterminados

Estas expansiones manejan una variable que podría no tener un valor.
Una variable está *sin definir* si nunca se le dio un valor, y está *vacía* si su valor es el string vacío, como en `name=""`.

| Expansión          | Si `name` está sin definir o vacía                |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | se expande a `word`                               |
| `${name:=word}`    | asigna `word` a `name` y luego se expande a `word` |
| `${name:?message}` | imprime `message` como error y detiene el script |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=` no puede asignar a parámetros posicionales, así que usa `:-` con ellos.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Con `:?`, un script al que le falta un valor se detiene con un error.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

El `1` justo antes del mensaje es el nombre del parámetro.
El nombre del script y el número de línea dependen de tu script.

También existe `${name:+word}`, que funciona al revés: se expande a `word` solo si `name` tiene un valor.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Cada una de estas formas se puede escribir sin los dos puntos: `${name-word}`, `${name=word}`, `${name?message}` y `${name+word}`.
En ese caso, un valor vacío cuenta como valor, y solo una variable sin definir se trata como ausente.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Cambiar mayúsculas y minúsculas

`^^` convierte un valor a mayúsculas, y `,,` lo convierte a minúsculas.
Un solo `^` o `,` cambia solo el primer carácter.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

Para cambiar mayúsculas y minúsculas se necesita bash 4.0 o posterior.
El bash que viene con macOS es más antiguo.

### Una expansión a la vez

No puedes aplicar una de estas formas al resultado de otra: algo como `${${path##*/}%.*}` es un error.
Para hacer dos cosas con un valor, usa dos pasos.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

El manual de bash describe estas y más formas en [Expansión de parámetros del shell][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
