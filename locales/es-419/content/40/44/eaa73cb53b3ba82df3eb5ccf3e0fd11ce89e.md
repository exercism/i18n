# Arrays

En Tcl, los arrays son tablas hash asociativas (clave de tipo string y su valor) implementadas a nivel de variable. Cada elemento `arr(key)` se comporta como una variable individual: puedes aplicar `set`, `append`, `lappend`, `incr` y `unset` directamente sobre él.

## Sintaxis de array y sustitución de claves

Dentro de `$arr(key)` o de `set arr(key) value`, Tcl realiza sustitución de variables y de comandos sobre `key`, pero no división de palabras:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Evita entrecomillar las claves dentro de los paréntesis (`$qty("red apple")` busca una clave cuyo nombre incluye literalmente los caracteres de comillas dobles).
Si quieres interpolar un elemento del array justo antes de letras o dígitos, encierra toda la referencia entre llaves: `${qty(red apple)}kg`.

## Subcomandos principales de `array`

- `array set arrName list`: rellena `arrName` a partir de una lista de pares clave-valor de longitud par. Llamar a `array set arrName {}` crea un array vacío si `arrName` todavía no existe.
- `array get arrName ?pattern?`: exporta las entradas que coincidan como una lista plana de pares clave-valor (el orden no está especificado).
- `array names arrName ?mode? ?pattern?`: devuelve las claves que coincidan (`-exact`, `-glob` o `-regexp`; por defecto, `-glob`).
- `array size arrName`: devuelve el número de elementos (`0` si `arrName` no existe).
- `array exists arrName`: devuelve `1` si `arrName` es un array, y `0` si es un escalar o no existe.
- `array unset arrName ?pattern?`: elimina los elementos que coincidan o elimina toda la variable array cuando se omite `pattern`.
- `array default set arrName value` (Tcl 9 / 8.7): establece un valor por defecto que se devuelve al leer una clave inexistente mediante `$arrName(missing)`.

## Depuración con `parray` y el array global `env`

`parray arrName ?pattern?` imprime en la salida estándar cada elemento de `arrName` que coincida, ordenado por clave. Resulta muy útil para depurar de forma interactiva en `tclsh`.

Tcl expone las variables de entorno del proceso a través del array global integrado `env`:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Modificar `env(VAR)` actualiza el entorno que heredan los procesos hijos lanzados desde Tcl.

## Pasar arrays y elegir entre `array` y `dict`

Como los arrays no son valores, no puedes escribir `return $myArray` ni pasar `$myArray` como argumento de un procedimiento.
En su lugar, tienes dos opciones:

1. Convertir entre array y lista o dict con `array get` y `array set`, o
2. Pasar el **nombre** del array y enlazarlo en el procedimiento llamado con `upvar`.

En Tcl moderno (8.5+ y 9.x), prefiere `dict` para los datos estructurados que se pasan entre procedimientos por valor o que necesitan anidamiento, y usa `array` para tablas locales mutables, para `env` o para enlaces respaldados por variables (como `-textvariable` o `vwait`).
