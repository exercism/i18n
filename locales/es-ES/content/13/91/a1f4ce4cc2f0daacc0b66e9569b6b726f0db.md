# Añadido a las instrucciones

## Particularidades de SNOBOL4

Tu código en `binary-search.sno` se ejecuta una vez por cada test.
Antes de cada ejecución, el test define estas variables:

- `INPUT.ARRAY`, el array ordenado, un string de números enteros separados por `;`, como `1;3;4;6;8;9;11`
- `INPUT.VALUE`, el valor que hay que buscar, un número entero

Un array vacío es la cadena vacía.

Guarda en `RESULT` la posición del valor en el array, como número.
El primer elemento está en la posición 0.

Si la entrada no es válida, guarda en su lugar este mensaje de error en `RESULT`:

- `value not in array`
