# Pistas

## General

- Las posiciones se cuentan desde 0, así que la carta de arriba de una pila de longitud `n` está en la posición `n - 1`.
- Un procedimiento cuyo nombre termina en `!` modifica la pila que recibe, y su valor de retorno no importa.
- En R6RS, la sección [Vectores][ref-r6rs-vectors] describe cada procedimiento de vectores.

## 1. Recupera una carta de la pila

- Un procedimiento devuelve el elemento que está en un índice.

## 2. Intercambia una carta en la pila

- Un procedimiento cambia el elemento que está en un índice, en la misma pila.

## 3. Conjura una pila de cartas

- Uno de los procedimientos que crean un vector recibe una longitud y un valor con el que llenarlo.
  Fíjate en el orden de sus argumentos.

## 4. Encanta la pila

- ¿Qué procedimiento crea un vector nuevo llamando a un procedimiento sobre cada elemento de otro?

## 5. Intercambia las cartas de arriba y de abajo

- Una vez que cambias una de las dos posiciones, la carta que estaba ahí ya no está, así que guárdala primero.
- `let` o `let*` te sirven para nombrar la posición de arriba y la carta guardada.

## 6. Encuentra una carta

- Un `let` con nombre puede recorrer las posiciones, empezando desde 0.
- El bucle necesita dos formas de detenerse: cuando encuentra la carta y cuando se acaban las posiciones.
  Verifica primero que se hayan acabado, para que nunca le pases a `vector-ref` una posición más allá del final.

## 7. Suma la pila

- Un vector se puede convertir en una lista, y el [concepto de procedimientos de orden superior][concept-higher-order-procedures] mostró formas de sumar una lista.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
