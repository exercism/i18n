# Pistas

## General

- En una clase inmutable no hay `new`. `create` parte de una variable de tipo `SAME`, que ya existe, como el `create` de la introducción.
- La rutina de atributo que recibe un valor no cambia la variable sobre la que se llama. Devuelve un nuevo rumbo, y por eso es lo que se devuelve.

## 1. Toma un rumbo

- `%` sitúa un número dentro del rango, pero `-10 % 360` es `350` solo porque el `%` de Sather nunca da un resultado negativo cuando el lado derecho es positivo. Así que un solo `%` basta por sí solo, sin ningún caso especial para los números negativos.
- La poscondición va entre el tipo de retorno y el `is`, y `result` es el rumbo que se devuelve. Se pueden leer sus grados a partir de él como con cualquier atributo.

## 2. Gira

- Suma el giro a los grados y crea un nuevo rumbo a partir del total con `#`.
- `create` ya vuelve a situar la respuesta dentro del rango, así que no hay que preocuparse por girar más allá del norte.

## 3. Compara

- Una sola línea: compara los dos `degrees`.
- El tipo del argumento es `SAME`, y lees su atributo de la forma habitual, con un punto.

## 4. Nombra el punto

- El truco consiste en desplazar medio segmento antes de dividir por el tamaño de un segmento, de modo que el *centro* de cada punto sea la referencia desde la que se mide. Después, hacer `%` con el número de puntos hace que el extremo superior del rango vuelva a caer sobre el norte, dejando 0 para el norte, 1 para el noreste, etcétera.
- Después, un `case` sobre ese número con los ocho nombres, y un `else`, que `case` siempre necesita aunque las ocho ramas cubran todos los valores posibles.

## 5. Escríbelo

- `+` une las piezas, pero solo a un string se le pueden sumar cosas. Aquí el número va primero, así que necesita `.str` para iniciar la unión. `"a" + 1` está bien; `1 + "a"` no compila.
- Llama a `point` en lugar de volver a calcular el nombre.
