# Instrucciones

Como futura maga, Elyse necesita practicar algunos conceptos básicos.
Tiene una pila de cartas que quiere manipular.

Para que las cosas sean un poco más fáciles, usa solo las cartas del 1 al 10, así que su pila de cartas se puede representar con un vector de números.
La posición de una carta es su índice en el vector: la posición 0 es la parte *inferior* de la pila y la última posición es la *superior*.

## 1. Sacar una carta de una pila

Para sacar una carta, define el procedimiento `get-card`, que recibe una pila y una posición.
Devuelve la carta que está en esa posición.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Intercambiar una carta en la pila

Hagamos un poco de prestidigitación: define el procedimiento `set-card!`, que recibe una pila, una posición y una carta de reemplazo.
Modifica la pila y coloca la carta de reemplazo en esa posición.
Su valor devuelto no importa.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Hacer aparecer una pila de cartas

Haz que aparezcan cartas de la nada: define el procedimiento `make-stack`, que recibe una carta y una cantidad.
Devuelve una nueva pila con esa cantidad de copias de la carta.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Encantar la pila

El hechizo favorito de Elyse duplica el valor de cada carta.
Define el procedimiento `enchant`, que recibe una pila.
Devuelve una nueva pila con cada carta duplicada y deja la pila original sin cambios.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Intercambiar las cartas de arriba y de abajo

Define el procedimiento `swap-top-and-bottom!`, que recibe una pila con al menos una carta.
Modifica la pila intercambiando sus cartas superior e inferior y deja las demás donde están.
Su valor devuelto no importa.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Encontrar una carta

Define el procedimiento `find-card`, que recibe una pila y una carta.
Devuelve la posición de la carta, o `#f` si la carta no está en la pila.
Si la carta aparece más de una vez, devuelve la posición más baja.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Sumar la pila

Define el procedimiento `stack-total`, que recibe una pila.
Devuelve la suma de todas las cartas de la pila, o 0 si la pila está vacía.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
