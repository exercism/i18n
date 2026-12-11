# Pistas

## General

- Usa `string match ?-nocase? pattern string` para todas las tareas.
- Encierra siempre entre llaves (`{...}`) los patrones glob literales para que Tcl no interprete `[...]` ni `\` antes de que se ejecute `string match`.
- Consulta la [página de manual de `string` de Tcl][tcl-string] para ver todos los detalles de `string match` y de la sintaxis glob.

## 1. Comparar una ruta con un patrón glob

- Pasa `$pattern` y `$path` directamente a `string match`.

## 2. Comparar una ruta sin distinguir mayúsculas y minúsculas

- Pasa la opción `-nocase` antes de `$pattern` y `$path` en `string match`.

## 3. Comprobar si una ruta de API tiene versión

- Combina el prefijo literal `/api/v`, una clase de caracteres de un solo dígito `[0-9]`, una `/` literal y `*` para cualquier parte final de la ruta.

## 4. Detectar una ruta comodín

- Escapa el asterisco literal con `\*` y rodéalo con comodines `*` por ambos lados para que coincida en cualquier parte de `$route`.

## 5. Validar una etiqueta entre corchetes

- Escapa los corchetes de apertura y cierre como `\[` y `\]`.
- Combina `?` (un carácter) con `*` (cero o más caracteres) entre los corchetes para exigir al menos un carácter dentro.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
