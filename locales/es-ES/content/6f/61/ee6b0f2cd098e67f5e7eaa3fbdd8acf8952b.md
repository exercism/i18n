# Acerca de

Las listas son la estructura de datos central de Scheme, como en todo Lisp: el nombre Lisp viene de «list processing».
El propio código de Scheme se escribe como listas, como sugieren los paréntesis.

## Pares

Una lista se construye a partir de [pares][ref-r6rs-pairs-lists].
Un par contiene dos valores y se crea con `cons`.
`car` devuelve el primer valor de un par y `cdr` (se pronuncia «could-er») devuelve el segundo.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Un par por sí solo se imprime con un punto entre sus dos valores.
Los curiosos nombres `car` y `cdr` vienen de [el ordenador para el que se escribió Lisp por primera vez][wiki-car-cdr].

## Listas

Una lista es una cadena de pares.
El `car` de cada par contiene un elemento y el `cdr` contiene el resto de la lista.
La cadena termina en la lista vacía, que se escribe `'()` (la comilla se explica más abajo).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Esta estructura es una [lista enlazada simple][wiki-linked-list].
Una cadena que termina en `'()` se llama *lista propia* y se imprime sin puntos.
Todo lo que hay en este concepto trata de listas propias.

### Crear listas

Construir una lista a partir de pares es tedioso, así que hay dos formas más cortas.

`list` acepta cualquier número de argumentos y devuelve una lista con sus valores:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Una comilla `'` delante de una lista la escribe literalmente, como datos.
Nada de lo que contiene se evalúa:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Sin la comilla, `(1 2 3)` intentaría llamar al número `1` como procedimiento, lo cual es un error.

La comilla es la forma abreviada de la forma especial [`quote`][ref-r6rs-quote], de la que hablaremos en el [concepto Símbolos][concept-symbols].

Ninguno de los procedimientos de este concepto modifica una lista: todos devuelven una nueva, o parte de una que ya existía.

Una lista entre comillas es una constante, y procedimientos como `set-car!` (del [concepto Listas de asociación][concept-association-lists]) nunca deben modificarla in situ.

Una lista puede contener cualquier mezcla de valores, incluidas otras listas:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Añadir al principio

`cons` añade un elemento al principio de una lista sin modificar la original:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

Esto es rápido, porque crea un solo par nuevo, sea cual sea la longitud de la lista.
La nueva lista comparte el resto de sus pares con la anterior.

Fíjate en el orden de los argumentos: el nuevo elemento va primero.
Si el primer argumento es a su vez una lista, se convierte en un único elemento del resultado:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Descomponer listas

Sobre una lista, `car` devuelve el primer elemento y `cdr` devuelve el resto de la lista.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

La lista vacía no tiene primer elemento ni resto, así que `(car '())` y `(cdr '())` son errores.

Las combinaciones de `car` y `cdr` tienen sus propios nombres, que se leen de derecha a izquierda.
Por ejemplo, `cadr` es el `car` del `cdr`, es decir, el segundo elemento.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS define estos nombres para hasta cuatro letras entre la `c` y la `r`, como `cadddr`.

### Comprobar listas

`null?` comprueba si se trata de la lista vacía, y `pair?` comprueba si se trata de un par, que es lo que es toda lista no vacía.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?` comprueba si se trata de una lista propia, incluida la lista vacía.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()` no es falso: en Scheme solo `#f` es falso.
Para comprobar si una lista está vacía, usa `null?`.

## Procedimientos sobre listas

Estos son algunos de los procedimientos de listas más útiles de R6RS.
La mayoría están en la [biblioteca base][ref-r6rs-pairs-lists], y `member` está en las [utilidades de listas][ref-r6rs-list-utilities].

`length` cuenta los elementos de una lista.
Una lista dentro de una lista cuenta como un solo elemento.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` une cualquier número de listas en una sola.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` devuelve una lista con los elementos en el orden contrario.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` devuelve el elemento que está en una posición, contando desde 0.
Una posición más allá del final de la lista es un error.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` busca un valor en una lista.
Si lo encuentra, devuelve el resto de la lista a partir de ese valor; si no, devuelve `#f`.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Una lista no vacía cuenta como verdadera, así que el resultado de `member` sirve directamente como condición en `if` o `cond`.
Si necesitas exactamente `#t`, conviértelo con `(if (member x lst) #t #f)`.

`member` compara valores con `equal?`, que funciona con números, strings y listas.
En el caso de los números, `equal?` compara también la exactitud: `(member 2 '(1.0 2.0 3.0))` es `#f`, aunque `(= 2 2.0)` es `#t`.
El [concepto Igualdad][concept-equality] explica `equal?` y sus parientes más rápidos `memv` y `memq`.

## Velocidad

Una lista es rápida de usar por delante y lenta de usar por detrás.

- `cons`, `car`, `cdr`, `null?` y `pair?` tardan lo mismo en una lista de cualquier longitud.
- `length`, `reverse`, `list-ref`, `member` y `append` recorren la lista, así que tardan más cuanto más larga es.
  `append` copia todas las listas menos la última.

Por eso lo habitual es construir una lista añadiendo al principio, y darle la vuelta al final si el orden importa.

## Para seguir leyendo

- [Listas y pares en The Scheme Programming Language][web-tspl-lists].
- [Pares][ref-guile-pairs] y [listas][ref-guile-lists] en el manual de Guile.
- [Cons][wiki-cons] en Wikipedia.

[ref-r6rs-pairs-lists]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.9
[ref-r6rs-quote]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.1
[ref-r6rs-list-utilities]: https://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-4.html#node_chap_3
[ref-guile-pairs]: https://www.gnu.org/software/guile/manual/html_node/Pairs.html
[ref-guile-lists]: https://www.gnu.org/software/guile/manual/html_node/Lists.html
[wiki-car-cdr]: https://en.wikipedia.org/wiki/CAR_and_CDR
[wiki-linked-list]: https://en.wikipedia.org/wiki/Linked_list
[wiki-cons]: https://en.wikipedia.org/wiki/Cons
[web-tspl-lists]: https://www.scheme.com/tspl4/objects.html#./objects:h3
[concept-symbols]: https://exercism.org/tracks/scheme/concepts/symbols
[concept-equality]: https://exercism.org/tracks/scheme/concepts/equality
[concept-association-lists]: https://exercism.org/tracks/scheme/concepts/association-lists
