# Acerca de

A maioria das linguagens devolve um único valor de uma função.
Para devolverem vários, empacotam-nos num tuplo, num array ou num objeto, que quem chama depois desempacota.

O Scheme também consegue fazer isso, com uma lista ou um par.
Mas também consegue devolver vários valores diretamente, sem construir uma estrutura de dados para os guardar.
Os valores chegam como valores separados, e quem chama dá um nome a cada um.

## Devolver vários valores

`values` devolve todos os seus argumentos, como valores separados:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

No REPL, tanto o Guile como o Chez Scheme imprimem cada valor na sua própria linha.
No Guile, aparecem assim:

```text
$1 = 1
$2 = 4
```

`(values x)`, com um argumento, é o mesmo que `x`, e `(values)` sem argumentos não devolve valor nenhum.

## Receber vários valores

Uma chamada a um procedimento que devolve vários valores não pode ser usada onde se espera um único valor, por exemplo como argumento de outro procedimento ou num `let`.
Em vez disso, o R6RS tem formas que os recebem.

### `let-values`

`let-values` é como `let`, mas cada ligação tem uma lista de nomes, um por cada valor:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Repara nos parênteses.
As ligações são uma lista, como no `let`; cada ligação é uma lista com os nomes e a expressão; e os nomes também são uma lista.
Por isso, uma única ligação começa com três parênteses de abertura.

Pode haver várias ligações, e cada uma pode ter qualquer número de nomes:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Tal como nos parâmetros de uma `lambda`, do [conceito Lambda][concept-lambda], um ponto antes do último nome recolhe os valores restantes numa lista, e um único nome sem parênteses recolhe-os todos:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

O número de nomes tem de corresponder ao número de valores, a menos que haja um ponto.
Demasiados valores, ou poucos, é um erro, tanto no Guile como no Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` avalia todas as expressões antes de ligar quaisquer nomes, como o `let`.
O `let*-values` liga-os um a um, como o `let*`, para que as expressões seguintes possam usar os nomes anteriores:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` é a forma básica sobre a qual as outras são construídas.
Recebe dois procedimentos: um *produtor*, que chama sem argumentos, e um *consumidor*, que chama com os valores que o produtor devolve, como argumentos:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Passar `list` como consumidor é uma forma rápida de ver todos os valores que um procedimento devolve.
O `let-values` costuma ser mais fácil de ler, porque os nomes ficam ao lado dos valores.

## Procedimentos incorporados que devolvem vários valores

O R6RS tem alguns.
O `partition` vem do [conceito Procedimentos de Ordem Superior][concept-higher-order-procedures], e o `hashtable-entries` do [conceito Tabelas de Dispersão][concept-hash-tables].

| Procedimento         | Devolve                                                  | Exemplo                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | os resultados de `div` e `mod`                           | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | os resultados de `div0` e `mod0`                         | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | a raiz quadrada inteira, e o que sobra                   | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | os elementos que passam um teste, e os que não passam    | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | as chaves de uma tabela de dispersão, e os valores pela mesma ordem | dois vetores                  |

O `div-and-mod` devolve os resultados de `div` e `mod`, do [conceito Números][concept-numbers], numa única chamada.
Calcular ambos ao mesmo tempo é mais barato do que chamar `div` e `mod` em separado.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

O `exact-integer-sqrt` devolve o maior número inteiro cujo quadrado não é superior ao seu argumento, e a diferença:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Valores ou uma lista?

Devolver vários valores diz a quem lê que o procedimento devolve sempre exatamente esse número de valores, cada um com o seu significado.
Uma lista diz que pode haver qualquer número, todos do mesmo tipo.

Os valores também evitam construir uma lista só para a desmontar outra vez.

Mas os valores não podem ser guardados, metidos numa lista nem passados como um único argumento.
Quando os resultados têm de ficar juntos, como numa tabela de resultados, devolve uma lista ou um registo, do [conceito Registos][concept-records].

Para transformar valores numa lista, usa `list` como consumidor de `call-with-values`.
Para transformar uma lista em valores, usa `apply`, do [conceito Procedimentos de Ordem Superior][concept-higher-order-procedures], com `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Onde o Guile e o Chez Scheme diferem

O R6RS diz que é um erro devolver vários valores onde se espera um só, mas deixa as implementações livres de fazer o que quiserem.

O Guile guarda discretamente o primeiro valor e descarta o resto:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

O Chez Scheme dá um erro:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Por isso, código que corre no Guile pode falhar no Chez Scheme.
Não contes com o comportamento do Guile: recebe os valores com `let-values` ou `call-with-values`.

A meio de um corpo, onde o resultado é descartado, vários valores não são problema em nenhum dos dois:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Para além do R6RS

`define-values` define um nome para cada valor, no nível superior ou no início de um corpo:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Funciona tanto no Guile como no Chez Scheme, e faz parte do R7RS, uma versão posterior da norma do Scheme, mas não do R6RS.

O `receive`, do [SRFI-8][web-srfi-8], liga os valores de uma única expressão:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

O Guile precisa de `(use-modules (srfi srfi-8))` antes, e o Chez Scheme não o tem.

## Leitura adicional

- [Control features][ref-r6rs-control] no R6RS, para `values` e `call-with-values`, e [Binding constructs][ref-r6rs-binding] para `let-values` e `let*-values`.
- [Multiple Values][web-tspl-values] em The Scheme Programming Language.
- [Multiple Values][ref-guile-values] no manual do Guile.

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
