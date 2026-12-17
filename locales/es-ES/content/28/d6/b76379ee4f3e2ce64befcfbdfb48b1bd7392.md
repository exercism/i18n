# Pistas

## General

- Las posiciones se cuentan desde 0, así que la carta superior de una pila de longitud `n` está en la posición `n - 1`.
- Un procedimiento cuyo nombre termina en `!` modifica la pila que recibe, y su valor devuelto no importa.
- [Vectores][ref-r6rs-vectors], en R6RS, describe todos los procedimientos de vectores.

## 1. Recupera una carta de una pila

- Hay un procedimiento que devuelve el elemento que está en un índice.

## 2. Intercambia una carta en la pila

- Hay un procedimiento que cambia el elemento que está en un índice, en el sitio.

## 3. Haz aparecer una pila de cartas

- Uno de los procedimientos que crean un vector recibe una longitud y un valor con el que rellenarlo.
  Fíjate en el orden de sus argumentos.

## 4. Hechiza la pila

- ¿Qué procedimiento crea un vector nuevo llamando a un procedimiento sobre cada elemento de otro?

## 5. Intercambia las cartas superior e inferior

- En cuanto asignas una de las dos posiciones, la carta que estaba ahí desaparece, así que guárdala antes.
- `let` o `let*` pueden dar nombre a la posición superior y a la carta guardada.

## 6. Encuentra una carta

- Un `let` con nombre puede recorrer las posiciones en un bucle, empezando por 0.
- El bucle necesita dos formas de detenerse: cuando encuentra la carta y cuando se queda sin posiciones.
  Comprueba primero que no se ha quedado sin posiciones, para que nunca se le pase a `vector-ref` una posición más allá del final.

## 7. Suma la pila

- Un vector se puede convertir en una lista, y el [concepto de procedimientos de orden superior][concept-higher-order-procedures] mostró formas de sumar una lista.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
