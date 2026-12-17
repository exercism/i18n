# Instrucciones

Una organización de investigación ha notado que algunos de sus investigadores junior han estado usando métodos poco óptimos en sus análisis.
Uno de estos métodos consiste en convertir las probabilidades en números de coma flotante de inmediato, antes de hacer más cálculos.

Los investigadores sénior prefieren usar fracciones exactas en los cálculos, que nunca pierden precisión.
Quieren saber si los hábitos de los investigadores junior han cambiado los resultados de sus estudios.

Había dos tipos de estudio:

- Se realizaron muchas pruebas, cada una con una probabilidad de éxito, y después se calculó la media de esas probabilidades.
- Se probaron muchos eventos independientes y se calculó la probabilidad de que ocurrieran todos multiplicando sus probabilidades.

Los investigadores sénior te piden que escribas procedimientos que muestren si usar números de coma flotante ha causado errores de redondeo, y que den el resultado exacto cuando así haya sido.

## 1. Da la razón entre éxitos y ensayos

Define el procedimiento `success-ratios`, que recibe dos arrays de la misma longitud, `successes` y `trials`.
En cada posición, `successes` contiene el número de éxitos sobre el número de ensayos que hay en `trials`.

Devuelve un array con las fracciones exactas de éxitos entre ensayos, en el mismo orden.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Obtén las probabilidades como números de coma flotante

Define el procedimiento `probabilities`, que recibe los mismos dos arrays.
Devuelve las mismas razones que la tarea 1, pero como números de coma flotante, tal como lo harían los investigadores junior.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Comprueba la media de las probabilidades

Define el procedimiento `check-mean`, que recibe los mismos dos arrays.

Calcula la media de las razones exactas de la tarea 1 y la media de los números de coma flotante de la tarea 2.
En cada caso, suma los números y divide entre cuántos hay.

Después, convierte la media exacta a número de coma flotante y compárala con la media de los números de coma flotante.

- Si son iguales, devuelve `#t`.
- Si son distintas, devuelve la media exacta.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Comprueba la probabilidad de eventos independientes

Define el procedimiento `check-probability`, que recibe los mismos dos arrays.

Multiplica entre sí las razones exactas de la tarea 1 y, por separado, los números de coma flotante de la tarea 2.
Después, convierte el producto exacto a número de coma flotante y compáralo con el producto de los números de coma flotante.

- Si son iguales, devuelve `#t`.
- Si son distintos, devuelve el producto exacto.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Recupera una fracción simple

Algunos informes antiguos solo dan una probabilidad como número de coma flotante, como `0.333`, redondeada a partir de una fracción que los investigadores ya no tienen.
A los investigadores sénior les gustaría recuperar una fracción probable.

Define el procedimiento `simplest-ratio`, que recibe un número de coma flotante `probability` y un valor exacto `tolerance`.
Devuelve la fracción exacta más simple, la que tiene el menor denominador, que no se aleje de `probability` más de `tolerance`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
