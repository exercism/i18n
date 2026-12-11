# Pistas

## General

- Escribe siempre entre llaves las expresiones de condición de `for` y `while` (`for {set i 0} {$i < $len} {incr i}` y `while {$days < $len}`), y no envuelvas las subexpresiones de las condiciones en `[expr {...}]`.
- Prefiere `foreach` cuando recorras todos los elementos de una lista en orden, y `for` cuando trabajes con límites de índice concretos o tamaños de paso personalizados.
- Los comandos de bucle de Tcl devuelven `""`, así que inicializa una variable acumuladora antes del bucle y devuélvela después.
- Consulta el [concepto de bucles][loops], el [concepto de listas][lists] y las páginas del manual oficial de Tcl 9.0 para [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] y [`continue`][tcl-continue].

## 1. Calcular el número total de aves visitantes

- Usa `foreach` para recorrer cada recuento diario de `$birdsPerDay` (pasando como primer argumento un nombre de variable sin `$`).
- Suma el recuento de cada día a un total acumulado con `incr`.

## 2. Calcular el número de aves visitantes en una semana concreta

- Calcula el índice inicial de `$week` con `expr {($week - 1) * 7}` y el índice final exclusivo como `7` días después.
- Usa un bucle `for` desde el índice inicial hasta el índice final, indexando cada elemento con `lindex`.

## 3. Corregir un error de recuento

- Recuerda que `incr` acepta un argumento de paso (`incr i 2`), que puedes colocar directamente en el script `next` de un bucle `for`.
- Lee el elemento actual con `lindex`, súmale `1` y actualiza la variable local `birdsPerDay` en el índice `$i` con `lset`.

## 4. Averiguar cuántos días se tardó en alcanzar un número objetivo de aves

- Gestiona `$target <= 0` desde el principio devolviendo `0`.
- Usa un bucle `while` que continúe mientras queden días en `$birdsPerDay` y tu total acumulado siga por debajo de `$target` (o sal antes con `break` en cuanto `$total >= $target`).
- Cuando termine el bucle, comprueba si `$total` alcanzó `$target` para decidir entre devolver el número de días o `-1`.

## 5. Sumar los recuentos de aves en los días de mucha actividad antes de un fallo de la cámara

- Recorre `$birdsPerDay` con `foreach` para inspeccionar el recuento de cada día.
- Si el recuento es `-1`, sal del bucle inmediatamente con `break`.
- Si el recuento es menor que `5`, sáltate el resto de la iteración con `continue` antes de sumarlo a tu total de días de mucha actividad.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
