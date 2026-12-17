# Pistas

## General

- Cada procedimiento devuelve un procedimiento, así que su cuerpo es una `lambda`.
- La `lambda` puede usar los parámetros del procedimiento que la rodea: eso es lo que la convierte en una clausura.
- Una transformación devuelve sus nuevas coordenadas como una lista, así que vuelve a sacarlas con `car` para la primera y con el `car` del `cdr` para la segunda.
  El `about.md` del [concepto de listas][concept-lists] muestra `cadr`, un atajo para esto.
- La [sección de R6RS sobre procedimientos][ref-r6rs-lambda] describe `lambda`.

## 1. Traduce las coordenadas

- La `lambda` toma las coordenadas del punto, y las distancias vienen de los propios parámetros de `translate2d`.

## 2. Escala las coordenadas

- Tiene la misma forma que la tarea 1, con un cálculo distinto.

## 3. Combina dos transformaciones

- `f` y `g` son procedimientos, así que la `lambda` puede llamarlos.
- `g` toma dos números, pero `f` devuelve una lista de dos números.
- Un `let` puede nombrar el resultado de `f`, de modo que puedes extraer de él las coordenadas.

## 4. Mantén las formas en el lienzo

- `let*` puede nombrar el resultado de `f` y, después, cada una de sus coordenadas.
- Una comparación como `<=` puede tomar más de dos argumentos, lo que hace breve una comprobación de rango.
- Ambas coordenadas deben estar en el lienzo, así que combina las dos comprobaciones con `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
