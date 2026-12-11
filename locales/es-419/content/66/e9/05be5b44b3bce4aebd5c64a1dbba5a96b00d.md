# Acerca de

La mayoría de los lenguajes devuelven un solo valor desde una función.
Para devolver varios, los empaquetan en una tupla, un array o un objeto, que quien llama desempaqueta después.

Scheme también puede hacer eso, con una lista o un par.
Pero además puede devolver varios valores directamente, sin construir una estructura de datos que los contenga.
Los valores llegan como valores separados, y quien llama le da un nombre a cada uno.

## Devolver varios valores

`values` devuelve todos sus argumentos, como valores separados:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

En el REPL, tanto Guile como Chez Scheme imprimen cada valor en su propia línea.
En Guile, se ven así:

```text
$1 = 1
$2 = 4
```

`(values x)` con un argumento es lo mismo que `x`, y `(values)` sin argumentos no devuelve ningún valor.

## Recibir varios valores

Una llamada a un procedimiento que devuelve varios valores no se puede usar donde se espera un solo valor, por ejemplo como argumento de otro procedimiento o dentro de un `let`.
Para eso, R6RS tiene formas que los reciben.

### `let-values`

`let-values` es como `let`, pero cada enlace tiene una lista de nombres, uno por cada valor:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Fíjate en los paréntesis.
Los enlaces son una lista, como en `let`; cada enlace es una lista con los nombres y la expresión; y los nombres también son una lista.
Por eso un solo enlace empieza con tres paréntesis de apertura.

Puede haber varios enlaces, y cada uno puede tener cualquier cantidad de nombres:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Igual que con los parámetros de una `lambda`, del [concepto Lambda][concept-lambda], un punto antes del último nombre recoge los valores restantes en una lista, y un solo nombre sin paréntesis los recoge todos:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

La cantidad de nombres debe coincidir con la cantidad de valores, salvo que haya un punto.
Que sobren valores o que falten es un error, tanto en Guile como en Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` evalúa todas las expresiones antes de enlazar cualquier nombre, como `let`.
`let*-values` los enlaza uno a la vez, como `let*`, así que las expresiones posteriores pueden usar los nombres anteriores:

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
Por lo general, `let-values` es más fácil de leer, ya que los nombres quedan junto a los valores.

## Procedimientos integrados que devuelven varios valores

R6RS tiene algunos.
`partition` viene del [concepto Procedimientos de orden superior][concept-higher-order-procedures], y `hashtable-entries`, del [concepto Tablas hash][concept-hash-tables].

| Procedimiento        | Devuelve                                                 | Ejemplo                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | los resultados de `div` y `mod`                          | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | los resultados de `div0` y `mod0`                        | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | la raíz cuadrada entera, y lo que sobra                  | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | los elementos que pasan una prueba, y los que no la pasan | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | las claves de una tabla hash, y los valores en el mismo orden | dos vectores               |

`div-and-mod` devuelve en una sola llamada los resultados de `div` y `mod`, del [concepto Números][concept-numbers].
Calcular ambos a la vez sale más barato que llamar a `div` y a `mod` por separado.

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
Una lista dice que puede haber cualquier cantidad, todos del mismo tipo.

Además, los valores evitan construir una lista solo para volver a desarmarla.

Pero los valores no se pueden almacenar, meter en una lista ni pasar como un solo argumento.
Cuando los resultados tienen que mantenerse juntos, como en una tabla de resultados, devuelve una lista o un registro, del [concepto Registros][concept-records].

Para convertir valores en una lista, usa `list` como consumidor de `call-with-values`.
Para convertir una lista en valores, usa `apply`, del [concepto Procedimientos de orden superior][concept-higher-order-procedures], junto con `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## En qué se diferencian Guile y Chez Scheme

R6RS dice que devolver varios valores donde se espera uno es un error, pero deja a las implementaciones en libertad de hacer lo que quieran.

Guile se queda sin avisar con el primer valor y descarta el resto:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme informa un error:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Así que el código que funciona en Guile puede fallar en Chez Scheme.
No te fíes del comportamiento de Guile: recibe los valores con `let-values` o con `call-with-values`.

En medio de un cuerpo, donde el resultado se descarta, varios valores están bien en ambos:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Más allá de R6RS

`define-values` define un nombre para cada valor, en el nivel superior o al inicio de un cuerpo:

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

## Para seguir leyendo

- [Funciones de control][ref-r6rs-control] en R6RS, para `values` y `call-with-values`, y [Construcciones de enlace][ref-r6rs-binding] para `let-values` y `let*-values`.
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
