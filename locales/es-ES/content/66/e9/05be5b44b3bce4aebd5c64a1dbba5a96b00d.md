# Acerca de

La mayoría de los lenguajes devuelven un valor de una función.
Para devolver varios, los empaquetan en una tupla, un array o un objeto, que quien llama desempaqueta después.

Scheme también puede hacerlo, con una lista o un par.
Pero también puede devolver varios valores directamente, sin construir una estructura de datos que los contenga.
Los valores llegan como valores independientes, y quien llama da un nombre a cada uno.

## Devolver varios valores

`values` devuelve todos sus argumentos, como valores independientes:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

En el REPL, tanto Guile como Chez Scheme imprimen cada valor en su propia línea.
En Guile, tienen este aspecto:

```text
$1 = 1
$2 = 4
```

`(values x)` con un argumento es lo mismo que `x`, y `(values)` sin argumentos no devuelve ningún valor.

## Recibir varios valores

Una llamada a un procedimiento que devuelve varios valores no se puede usar donde se espera un solo valor, por ejemplo como argumento de otro procedimiento o en un `let`.
En su lugar, R6RS tiene formas que los reciben.

### `let-values`

`let-values` es como `let`, pero cada enlace tiene una lista de nombres, uno para cada valor:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Fíjate en los paréntesis.
Los enlaces son una lista, como en `let`; cada enlace es una lista con los nombres y la expresión; y los nombres también son una lista.
Así que un solo enlace empieza con tres paréntesis de apertura.

Puede haber varios enlaces, y cada uno puede tener cualquier número de nombres:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Como en los parámetros de una `lambda`, del [concepto Lambda][concept-lambda], un punto antes del último nombre recoge los valores restantes en una lista, y un solo nombre sin paréntesis los recoge todos:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

El número de nombres debe coincidir con el número de valores, salvo que haya un punto.
Si hay demasiados valores o demasiado pocos, se produce un error, tanto en Guile como en Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` evalúa todas las expresiones antes de enlazar ningún nombre, como `let`.
`let*-values` los enlaza uno a uno, como `let*`, así que las expresiones posteriores pueden usar los nombres anteriores:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` es la forma básica sobre la que se construyen las demás.
Recibe dos procedimientos: un *productor*, al que llama sin argumentos, y un *consumidor*, al que llama con los valores que devuelve el productor, como argumentos:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Pasar `list` como consumidor es una forma rápida de ver todos los valores que devuelve un procedimiento.
`let-values` suele ser más fácil de leer, ya que los nombres están junto a los valores.

## Procedimientos integrados que devuelven varios valores

R6RS tiene unos cuantos.
`partition` viene del [concepto Procedimientos de orden superior][concept-higher-order-procedures], y `hashtable-entries` del [concepto Tablas hash][concept-hash-tables].

| Procedimiento        | Devuelve                                                 | Ejemplo                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | los resultados de `div` y `mod`                          | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | los resultados de `div0` y `mod0`                        | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | la raíz cuadrada entera y lo que sobra                   | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | los elementos que pasan una prueba y los que no la pasan | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | las claves de una tabla hash y los valores en el mismo orden | dos vectores                  |

`div-and-mod` devuelve los resultados de `div` y `mod`, del [concepto Números][concept-numbers], en una sola llamada.
Calcular ambos a la vez es más barato que llamar a `div` y `mod` por separado.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` devuelve el mayor número entero cuyo cuadrado no supera su argumento, y la diferencia:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## ¿Valores o una lista?

Devolver varios valores le dice a quien lee que el procedimiento siempre devuelve exactamente esa cantidad, cada uno con su propio significado.
Una lista indica que puede haber cualquier número, todos del mismo tipo.

Los valores también evitan construir una lista solo para volver a descomponerla.

Pero los valores no se pueden almacenar, meter en una lista ni pasar como un solo argumento.
Cuando los resultados deban mantenerse juntos, como en una tabla de resultados, devuelve una lista o un registro, del [concepto Registros][concept-records].

Para convertir valores en una lista, usa `list` como consumidor de `call-with-values`.
Para convertir una lista en valores, usa `apply`, del [concepto Procedimientos de orden superior][concept-higher-order-procedures], con `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## En qué se diferencian Guile y Chez Scheme

R6RS dice que devolver varios valores donde se espera uno es un error, pero deja que las implementaciones hagan lo que quieran.

Guile se queda sin avisar con el primer valor y descarta el resto:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme informa de un error:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Así que el código que se ejecuta en Guile puede fallar en Chez Scheme.
No confíes en el comportamiento de Guile: recibe los valores con `let-values` o `call-with-values`.

En mitad de un cuerpo, donde el resultado se descarta, varios valores están bien en ambos:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Más allá de R6RS

`define-values` asigna un nombre a cada valor, en el nivel superior o al principio de un cuerpo:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Funciona tanto en Guile como en Chez Scheme, y forma parte de R7RS, una versión posterior del estándar de Scheme, pero no de R6RS.

`receive`, de [SRFI-8][web-srfi-8], enlaza los valores de una sola expresión:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile necesita `(use-modules (srfi srfi-8))` antes, y Chez Scheme no lo tiene.

## Lecturas adicionales

- [Funcionalidades de control][ref-r6rs-control] en R6RS, para `values` y `call-with-values`, y [Construcciones de enlace][ref-r6rs-binding] para `let-values` y `let*-values`.
- [Valores múltiples][web-tspl-values] en The Scheme Programming Language.
- [Valores múltiples][ref-guile-values] en el manual de Guile.

[ref-r6rs-control]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.15
[ref-r6rs-binding]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.6
[ref-guile-values]: https://www.gnu.org/software/guile/manual/html_node/Multiple-Values.html
[web-tspl-values]: https://www.scheme.com/tspl4/control.html#./control:h8
[web-srfi-8]: https://srfi.schemers.org/srfi-8/srfi-8.html
[concept-lambda]: https://exercism.org/tracks/scheme/concepts/lambda
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
[concept-hash-tables]: https://exercism.org/tracks/scheme/concepts/hash-tables
[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
[concept-records]: https://exercism.org/tracks/scheme/concepts/records
