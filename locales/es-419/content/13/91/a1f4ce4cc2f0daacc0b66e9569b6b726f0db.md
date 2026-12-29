# Anexo de instrucciones

## Particularidades de SNOBOL4

Tu código en `binary-search.sno` se ejecuta una vez por cada prueba.
Antes de cada ejecución, la prueba define estas variables:

- `INPUT.ARRAY`, la lista ordenada, una string de enteros unidos por `;`, como `1;3;4;6;8;9;11`
- `INPUT.VALUE`, el valor que hay que encontrar, un entero

Una lista vacía es la string nula.

Coloca en `RESULT` la posición del valor en la lista, como número.
El primer elemento está en la posición 0.

Si los datos de entrada no son válidos, coloca en su lugar este mensaje de error en `RESULT`:

- `value not in array`
