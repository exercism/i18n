# Introducción a los documentos aquí

En el scripting de Bash, un «documento aquí» (o «heredoc») redirige varias líneas de entrada a un comando o programa, como si las escribieras directamente en el terminal.
Es una herramienta potente para incrustar texto de varias líneas dentro de tus scripts sin necesidad de ficheros externos ni de una compleja manipulación de strings.

## Características y sintaxis clave

1. Delimitador: un heredoc empieza con el operador `<<` seguido de una palabra delimitadora (a la que a menudo se llama «marcador» o «terminador»).
   Esta palabra delimitadora puede ser cualquier palabra que elijas, pero es habitual usar algo como `EOF`, `END` o `TEXT` por claridad.
   Para que el código sea más legible, puedes usar algo descriptivo como delimitador, por ejemplo `END_INSTALLATION_INSTRUCTIONS`.

1. Contenido: después del `<< DELIMITER` inicial, escribes el contenido que quieres redirigir.
   Puede ser varias líneas de texto, código o cualquier otra cosa.

1. Terminación: el heredoc termina cuando la palabra delimitadora vuelve a aparecer sola en una línea, sin espacios en blanco al principio ni al final.

## Sintaxis básica

```bash
command << DELIMITER
  Content line 1
  Content line 2
  ...
  Content line N
DELIMITER
```

## Cómo funciona

* Bash lee todas las líneas entre el `<< DELIMITER` inicial y el `DELIMITER` final.
* Bash conecta este contenido a la entrada estándar del comando.
* El comando procesa esta entrada como si viniera del teclado.

### Ejemplo 1: salida de texto simple

```bash
cat << EOF
This is the first line.
This is the second line.
This is the third line.
EOF
```

Salida:

```plaintext
This is the first line.
This is the second line.
This is the third line.
```

En este ejemplo:

* `cat` es el comando.
* `<< EOF` inicia el heredoc con `EOF` como delimitador.
* Las tres líneas de texto son el contenido.
* `EOF` por sí solo en una línea pone fin al heredoc.
* Después, `cat` muestra el contenido que ha recibido.

### Ejemplo 2: usarlo con wc (recuento de palabras)

```bash
wc -l << END
Line 1
Line 2
Line 3
END
```

Salida:

```plaintext
3
```

Aquí, `wc -l` cuenta el número de líneas.
El heredoc proporciona las tres líneas como entrada.

### Ejemplo 3: pasar datos a un script

El script:

```bash
#!/usr/bin/env bash

# Script to process input
while IFS= read -r line; do
  echo "Processing: $line"
done
```

Llama al script desde un prompt de bash interactivo con un heredoc:

```bash
./your_script << MY_DATA
Item 1
Item 2
Item 3
MY_DATA
```

Salida:

```plaintext
Processing: Item 1
Processing: Item 2
Processing: Item 3
```

## Variaciones y características avanzadas

### Contenido literal

Bash realiza expansión de variables, sustitución de comandos y expansión aritmética dentro de un heredoc.
En este sentido, los heredocs se comportan como strings entre comillas dobles.

```bash
cat << EOF
The value of HOME is $HOME
The current date is $(date)
Two plus two is $((2 + 2))
EOF
```

Salida:

```plaintext
The value of HOME is /home/glennj
The current date is Thu Apr 24 13:47:32 EDT 2025
Two plus two is 4
```

Cuando el delimitador va entrecomillado (con comillas simples o dobles), estas expansiones se bloquean.
El contenido se toma de forma literal.
Esto es como los strings entre comillas simples.

```bash
cat << 'EOF'
The value of $HOME is not expanded here.
The result of $(date) is not executed.
Two plus two is calculated by $((2 + 2))
EOF
```

Salida:

```plaintext
The value of $HOME is not expanded here.
The result of $(date) is not executed.
Two plus two is calculated by $((2 + 2))
```

### Eliminar las tabulaciones iniciales

Si usas `<<-` (con un guion final) en lugar de `<<`, Bash eliminará los _caracteres de tabulación_ iniciales de cada línea del heredoc.
Esto es útil para sangrar el contenido del heredoc dentro de tu script sin que afecte a la salida.

```bash
# Note, the leading whitespace is tab characters only, not spaces!
# The ending delimiter can have leading tabs as well.
cat <<- END
	This line has 1 leading tab.
	  This line has a leading tab and some spaces.
		This line has 2 leading tabs.
	END
```

La salida se imprime con todas las tabulaciones iniciales eliminadas:

```plaintext
This line has 1 leading tab.
  This line has a leading tab and some spaces.
This line has 2 leading tabs.
```

~~~~exercism/caution
El autor no recomienda este uso.
Aunque puede mejorar la legibilidad del script,

1. es fácil que sustituyas los caracteres de tabulación por espacios sin querer (puede que tu editor lo haga automáticamente), y 
1. es difícil distinguir la diferencia entre espacios y tabulaciones.
~~~~

## Cuándo usar documentos aquí

* Entrada de varias líneas: cuando necesitas proporcionar varias líneas de texto a un comando.
* Ficheros de configuración: incrustar pequeños fragmentos de configuración dentro de un script.
* Generación de código: crear código sobre la marcha dentro de un script.
* Interacciones con scripts: simular la entrada del usuario para programas interactivos.
* Evitar ficheros externos: cuando quieres evitar crear ficheros temporales.

Un uso típico podría ser proporcionar un texto de ayuda:

```bash
#!/usr/bin/env bash

usage() {
    cat << END_USAGE
Refresh database tables.

usage: ${0##*/} [-h|--help] [-A|--no-archive]

where: --no-archive flag will _skip_ the archive jobs
END_USAGE
}

# ... parsing command line options here ...

if [[ $flag_help == "true" ]]; then
  usage
  exit 0
fi
```

## Posibles inconvenientes

* Los documentos incrustados grandes pueden hacer que tu código sea más difícil de leer.
  Puede ser mejor distribuir tu script con la documentación en ficheros aparte.
* Los documentos aquí pueden romper el flujo del código.
  Puede que estés en una sección de código muy anidada cuando quieras pasar algo de texto a un programa.
  La sangría del heredoc puede chocar con el código que la rodea.

## Cadenas aquí

Al igual que los documentos aquí, las _cadenas aquí_ (o «herestrings») proporcionan entrada a un comando.
Sin embargo, mientras que los heredocs se dan como un bloque de texto, las herestrings se dan como un único string de texto.
Las cadenas aquí usan la sintaxis `<<< "text"`.

```bash
tr 'a-z' 'A-Z' <<< "upper case this string"
```

Salida:

```plaintext
UPPER CASE THIS STRING
```

A diferencia de los heredocs, no se necesita un delimitador final.

### ¿Por qué usar cadenas aquí?

Se puede usar una tubería en lugar de una cadena aquí:

```bash
echo "upper case this string" | tr 'a-z' 'A-Z'
```

Entonces, ¿por qué usar una cadena aquí?

Imagina el caso en el que obtienes el string como salida de un cálculo que tarda mucho y quieres pasar el resultado a dos comandos distintos.
Si usas tuberías, tienes que ejecutar el cálculo dos veces:

```bash
some_long_running_calculation | first_command
some_long_running_calculation | second_command
```

Un enfoque más eficiente es capturar la salida del cálculo (usando la sustitución de comandos) y usar cadenas aquí para proporcionar entrada a los dos comandos siguientes:

```bash
result=$( some_long_running_calculation )
first_command <<< "$result"
second_command <<< "$result"
```

Esta es una aplicación real de ese ejemplo:

* capturar la respuesta JSON de una consulta a una API REST (que está paginada),
* pasar los datos JSON a un programa jq para analizar los resultados y volcarlos en un fichero, y después
* pasar los datos JSON a otro programa jq para determinar la URL de la siguiente consulta.

```bash
# initialize the output CSV file
echo "ID,VALUE" > data.csv

url='https://example.com/api/query?page=1'

while true; do
  json=$( curl "$url" )

  # convert the results part of the response into CSV
  jq -r '.results[] | [.id, .value] | @csv' <<< "$json"

  # get the URL for the next page
  url=$( jq -r '.next_url // ""' <<< "$json" )
  if [[ "$url" == "" ]]; then
    break
  fi
done >> data.csv
```

Fíjate en la posición de la redirección de la salida.
Toda la salida del bucle `while` se añadirá al fichero `data.csv`.

## Heredocs y herestrings como redirección

Como no son más que formas de redirección, se pueden combinar con otras operaciones de redirección:

```bash
cat << END_OF_TEXT > output.txt
This is my important text.
END_OF_TEXT

awk '...' <<< "$my_var" >> result.csv
```

## En resumen

Los documentos aquí (o «heredocs») son una forma flexible y cómoda de gestionar entradas de varias líneas en scripts de Bash.
Simplifican el proceso de incrustar texto y datos directamente en tus scripts, lo que los hace más autónomos y más fáciles de leer.

Las cadenas aquí (o «herestrings») son como los documentos aquí, pero ofrecen una sintaxis más sencilla y más dinámica.
