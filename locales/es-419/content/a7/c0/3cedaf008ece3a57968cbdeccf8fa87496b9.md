# Instrucciones

Una organización de investigación notó que algunos de sus investigadores junior han estado usando métodos poco óptimos en sus análisis.
Uno de esos métodos consiste en convertir las probabilidades a números de punto flotante de inmediato, antes de hacer más cálculos.

Los investigadores senior prefieren usar fracciones exactas en los cálculos, que nunca pierden precisión.
Quieren saber si los hábitos de los investigadores junior cambiaron los resultados de sus estudios.

Hubo dos tipos de estudio:

- Se realizaron muchas pruebas, cada una con una probabilidad de éxito, y luego se calculó la media de esas probabilidades.
- Se probaron muchos eventos independientes y se calculó la probabilidad de que todos ocurran multiplicando sus probabilidades entre sí.

Los investigadores senior te piden que escribas procedimientos que muestren si el uso de números de punto flotante ha causado errores de redondeo, y que den el resultado exacto cuando así haya sido.

## 1. Da la razón entre éxitos e intentos

Define el procedimiento `success-ratios`, que recibe dos listas de la misma longitud, `successes` y `trials`.
En cada posición, `successes` contiene la cantidad de éxitos sobre la cantidad de intentos en `trials`.

Devuelve una lista con las fracciones exactas de éxitos sobre intentos, en el mismo orden.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Obtén las probabilidades como números de punto flotante

Define el procedimiento `probabilities`, que recibe las mismas dos listas.
Devuelve las mismas razones de la tarea 1, pero como números de punto flotante, tal como lo harían los investigadores junior.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Comprueba la media de las probabilidades

Define el procedimiento `check-mean`, que recibe las mismas dos listas.

Calcula la media de las razones exactas de la tarea 1 y la media de los números de punto flotante de la tarea 2.
En cada caso, suma los números y luego divide entre cuántos hay.

Después convierte la media exacta a un número de punto flotante y compárala con la media de los números de punto flotante.

- Si son iguales, devuelve `#t`.
- Si difieren, devuelve la media exacta.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Comprueba la probabilidad de eventos independientes

Define el procedimiento `check-probability`, que recibe las mismas dos listas.

Multiplica entre sí las razones exactas de la tarea 1 y, por separado, los números de punto flotante de la tarea 2.
Después convierte el producto exacto a un número de punto flotante y compáralo con el producto de los números de punto flotante.

- Si son iguales, devuelve `#t`.
- Si difieren, devuelve el producto exacto.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Recupera una fracción simple

Algunos informes antiguos dan solo una probabilidad como número de punto flotante, como `0.333`, redondeada a partir de una fracción que los investigadores ya no tienen.
A los investigadores senior les gustaría recuperar una fracción probable.

Define el procedimiento `simplest-ratio`, que recibe un número de punto flotante `probability` y una `tolerance` exacta.
Devuelve la fracción exacta más simple, la que tiene el menor denominador, que esté dentro de `tolerance` respecto de `probability`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
