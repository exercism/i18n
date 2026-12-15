# Pistas

## General

- No hay `new` en una clase inmutable.
  `create` empieza con una variable de tipo `SAME`, que ya existe, como lo hace el `create` de la introducción.
- La rutina de atributo que recibe un valor no cambia la variable sobre la que se llama.
  Devuelve un rumbo nuevo, y por eso es lo que se devuelve.

## 1. Toma un rumbo

- `%` pone un número dentro del rango, pero `-10 % 360` es `350` solo porque el `%` de Sather nunca da un resultado negativo cuando el lado derecho es positivo.
  Así que un único `%` basta por sí solo, sin necesidad de un caso especial para los negativos.
- La postcondición va entre el tipo de retorno y el `is`, y `result` es el rumbo que se devuelve.
  Sus grados se pueden leer igual que los de cualquier atributo.

## 2. Gira

- Suma el giro a los grados y crea un rumbo nuevo a partir del total con `#`.
- `create` ya vuelve a poner la respuesta dentro del rango, así que no hay nada que hacer con respecto a girar más allá del norte.

## 3. Compara

- Una sola línea: compara los dos `degrees`.
- El tipo del argumento es `SAME`, y lees su atributo de la manera habitual, con un punto.

## 4. Nombra el punto

- El truco es desplazar medio segmento antes de dividir por el tamaño de un segmento, para que se mida desde el *centro* de cada punto.
  Después, aplicar `%` con el número de puntos hace que el final del rango vuelva a caer sobre el norte, de modo que queda 0 para el norte, 1 para el noreste, y así sucesivamente.
- Luego, un `case` sobre ese número, con los ocho nombres, y un `else`, que `case` siempre necesita aunque las ocho ramas cubran todos los valores posibles.

## 5. Anótalo

- `+` une las piezas, pero solo a un string se le pueden sumar cosas.
  Aquí el número va primero, así que necesita `.str` para iniciar la unión.
  `"a" + 1` está bien; `1 + "a"` no compila.
- Llama a `point` en lugar de volver a calcular el nombre.
