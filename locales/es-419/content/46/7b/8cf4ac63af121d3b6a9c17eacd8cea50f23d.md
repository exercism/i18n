# Pruebas

Cada ejercicio tiene un programa de pruebas, `test.sno`.
Lee tu archivo de solución, lo compila con `CODE` y lo ejecuta una vez por cada caso de prueba.

Antes de cada ejecución, el programa de pruebas establece las variables que lee tu solución: las que tienen nombres que empiezan con `INPUT.`, como `INPUT.YEAR`, y `PROPERTY`, el nombre de la propiedad que se está probando.
Tu solución deja su respuesta en `RESULT`.
El esqueleto de cada ejercicio muestra las variables de entrada que usa.

## Ejecutar las pruebas

Desde la carpeta del ejercicio, ejecuta:

```shell
snobol4 test.sno
```

El programa imprime una línea por cada prueba, que termina en `... OK` o `... FAIL`, y después un resumen como `9 tests. 9 passes, 0 failures.`.
Su estado de salida es el número de fallos.

Para ejecutar solo algunas pruebas, indica sus números:

```shell
snobol4 test.sno 2 5 7
```

Para listar las pruebas y sus números:

```shell
snobol4 test.sno -list
```

## Ejecutar tu solución por sí sola

La primera línea de cada esqueleto lee la entrada del teclado cuando ejecutas la solución por sí sola:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

El programa de pruebas establece `DESCRIPTION`, así que durante las pruebas `IDENT` falla y la línea no hace nada.
Para ver tu respuesta cuando ejecutas `snobol4 leap.sno` y escribes un año, agrega `OUTPUT = RESULT` justo antes de la línea `END`.

## Escribir tu solución

- Mantén toda tu solución arriba de la línea `END` del archivo de solución.
- No saltes a `END` desde tu solución.
  Deja que se ejecute hasta su última sentencia o salta a una etiqueta tuya colocada justo antes de `END`.
- Las líneas de comentario, que empiezan con `*`, y las líneas de continuación, que empiezan con `+` o `.`, funcionan como en cualquier programa SNOBOL4.
- Las variables conservan sus valores de una prueba a la siguiente, así que asigna un valor a cada variable antes de usarla.
