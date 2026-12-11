# Sobre

A maioria das linguagens retorna um único valor de uma função.
Para retornar vários, elas os empacotam em uma tupla, um array ou um objeto, que quem chama desempacota depois.

Scheme também consegue fazer isso, com uma lista ou um par.
Mas também consegue retornar vários valores diretamente, sem montar uma estrutura de dados para guardá-los.
Os valores chegam como valores separados, e quem chama dá um nome a cada um.

## Retornando vários valores

`values` retorna todos os seus argumentos, como valores separados:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

No REPL, tanto o Guile quanto o Chez Scheme imprimem cada valor em sua própria linha.
No Guile, eles aparecem assim:

```text
$1 = 1
$2 = 4
```

`(values x)` com um argumento é o mesmo que `x`, e `(values)` sem argumentos não retorna valor nenhum.

## Recebendo vários valores

Uma chamada de procedimento que retorna vários valores não pode ser usada onde se espera um único valor, por exemplo como argumento de outro procedimento, ou em um `let`.
Para isso, o R6RS tem formas que recebem esses valores.

### `let-values`

`let-values` é como `let`, mas cada associação tem uma lista de nomes, um para cada valor:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Atenção aos parênteses.
As associações são uma lista, como em `let`; cada associação é uma lista com os nomes e a expressão; e os nomes também são uma lista.
Por isso, uma única associação começa com três parênteses de abertura.

Pode haver várias associações, e cada uma pode ter qualquer número de nomes:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Como nos parâmetros de uma `lambda`, do [conceito de Lambda][concept-lambda], um ponto antes do último nome recolhe os valores restantes em uma lista, e um único nome sem parênteses recolhe todos eles:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

O número de nomes deve corresponder ao número de valores, a menos que haja um ponto.
Valores demais ou de menos são um erro, tanto no Guile quanto no Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` avalia todas as expressões antes de associar qualquer nome, como `let`.
`let*-values` associa uma de cada vez, como `let*`, então as expressões seguintes podem usar os nomes anteriores:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` é a forma básica sobre a qual as outras são construídas.
Ela recebe dois procedimentos: um *produtor*, que ela chama sem argumentos, e um *consumidor*, que ela chama com os valores que o produtor retorna, como argumentos:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Passar `list` como consumidor é um jeito rápido de ver todos os valores que um procedimento retorna.
`let-values` costuma ser mais fácil de ler, já que os nomes ficam ao lado dos valores.

## Procedimentos nativos que retornam vários valores

O R6RS tem alguns.
`partition` vem do [conceito de Procedimentos de Ordem Superior][concept-higher-order-procedures], e `hashtable-entries` do [conceito de Tabelas Hash][concept-hash-tables].

| Procedimento         | Retorna                                                  | Exemplo                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | os resultados de `div` e `mod`                           | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | os resultados de `div0` e `mod0`                         | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | a raiz quadrada inteira, e o que sobra                   | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | os elementos que passam em um teste, e os que não passam | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | as chaves de uma tabela hash, e os valores na mesma ordem | dois vetores                  |

`div-and-mod` retorna os resultados de `div` e `mod`, do [conceito de Números][concept-numbers], em uma só chamada.
Calcular os dois de uma vez sai mais barato do que chamar `div` e `mod` separadamente.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` retorna o maior número inteiro cujo quadrado não passa do seu argumento, e a diferença:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Valores ou uma lista?

Retornar vários valores avisa a quem lê que o procedimento sempre retorna exatamente essa quantidade, cada um com seu próprio significado.
Uma lista diz que pode haver qualquer quantidade, todos do mesmo tipo.

Valores também evitam montar uma lista só para desmontá-la de novo.

Mas valores não podem ser guardados, colocados em uma lista nem passados adiante como um único argumento.
Quando os resultados precisam ficar juntos, como em uma tabela de resultados, retorne uma lista ou um registro, do [conceito de Registros][concept-records].

Para transformar valores em uma lista, use `list` como consumidor de `call-with-values`.
Para transformar uma lista em valores, use `apply`, do [conceito de Procedimentos de Ordem Superior][concept-higher-order-procedures], junto com `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Onde Guile e Chez Scheme diferem

O R6RS diz que é um erro retornar vários valores onde se espera um, mas deixa as implementações livres para fazer o que quiserem.

O Guile fica quieto, mantém o primeiro valor e descarta o resto:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

O Chez Scheme reporta um erro:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Então um código que roda no Guile pode falhar no Chez Scheme.
Não conte com o comportamento do Guile: receba os valores com `let-values` ou `call-with-values`.

No meio de um corpo, onde o resultado é descartado, vários valores funcionam nos dois:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Além do R6RS

`define-values` define um nome para cada valor, no nível superior ou no início de um corpo:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Funciona tanto no Guile quanto no Chez Scheme, e faz parte do R7RS, uma versão posterior do padrão Scheme, mas não do R6RS.

`receive`, do [SRFI-8][web-srfi-8], associa os valores de uma única expressão:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

O Guile precisa de `(use-modules (srfi srfi-8))` antes, e o Chez Scheme não tem essa forma.

## Para saber mais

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
