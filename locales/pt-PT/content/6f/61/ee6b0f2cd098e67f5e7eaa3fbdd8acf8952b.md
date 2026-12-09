# Acerca

As listas são a estrutura de dados central do Scheme, como em todos os Lisp: o nome Lisp vem de "list processing".
O próprio código Scheme escreve-se como listas, como os parênteses sugerem.

## Pares

Uma lista constrói-se a partir de [pares][ref-r6rs-pairs-lists].
Um par contém dois valores e cria-se com `cons`.
`car` devolve o primeiro valor de um par e `cdr` (pronuncia-se "could-er") devolve o segundo.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Um par isolado imprime-se com um ponto entre os dois valores.
Os nomes estranhos `car` e `cdr` vêm [do computador para o qual o Lisp foi escrito pela primeira vez][wiki-car-cdr].

## Listas

Uma lista é uma cadeia de pares.
O `car` de cada par contém um elemento e o `cdr` contém o resto da lista.
A cadeia termina na lista vazia, escrita `'()` (a marca de citação é explicada mais adiante).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Esta estrutura é uma [lista simplesmente ligada][wiki-linked-list].
Uma cadeia que termina em `'()` chama-se *lista própria* e imprime-se sem pontos.
Tudo neste conceito diz respeito a listas próprias.

### Criar listas

Construir uma lista a partir de pares é fastidioso, por isso há duas formas mais curtas.

`list` recebe qualquer número de argumentos e devolve uma lista com os respetivos valores:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Uma marca de citação `'` antes de uma lista escreve-a literalmente, como dados.
Nada no seu interior é avaliado:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Sem a citação, `(1 2 3)` tentaria chamar o número `1` como procedimento, o que é um erro.

A marca de citação é uma forma abreviada da forma especial [`quote`][ref-r6rs-quote], que será abordada no [conceito Símbolos][concept-symbols].

Nenhum dos procedimentos deste conceito altera uma lista: todos devolvem uma lista nova, ou parte de uma lista existente.

Uma lista citada é uma constante e nunca deve ser alterada no local por procedimentos como `set-car!` (do [conceito Listas de Associação][concept-association-lists]).

Uma lista pode conter qualquer mistura de valores, incluindo outras listas:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Acrescentar à frente

`cons` acrescenta um elemento à frente de uma lista, sem alterar a original:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

Isto é rápido, porque cria apenas um par novo, qualquer que seja o comprimento da lista.
A nova lista partilha os restantes pares com a antiga.

Repara na ordem dos argumentos: o novo elemento vem primeiro.
Se o primeiro argumento for ele próprio uma lista, passa a ser um único elemento do resultado:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Desmontar listas

Numa lista, `car` devolve o primeiro elemento e `cdr` devolve o resto da lista.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

A lista vazia não tem primeiro elemento nem resto, por isso `(car '())` e `(cdr '())` são erros.

As combinações de `car` e `cdr` têm nomes próprios, que se leem da direita para a esquerda.
Por exemplo, `cadr` é o `car` do `cdr`, ou seja, o segundo elemento.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

O R6RS define estes nomes para até quatro letras entre o `c` e o `r`, como em `cadddr`.

### Testar listas

`null?` testa se algo é a lista vazia; `pair?` testa se algo é um par, e qualquer lista não vazia é um par.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?` testa se algo é uma lista própria, incluindo a lista vazia.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()` não é falso: em Scheme só `#f` é falso.
Para testar se uma lista está vazia, usa `null?`.

## Procedimentos sobre listas

Estes são alguns dos procedimentos sobre listas mais úteis do R6RS.
A maioria está na [biblioteca base][ref-r6rs-pairs-lists], e o `member` está nos [utilitários de listas][ref-r6rs-list-utilities].

`length` conta os elementos de uma lista.
Uma lista dentro de outra conta como um único elemento.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` junta qualquer número de listas numa só.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` devolve uma lista com os elementos pela ordem inversa.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` devolve o elemento que está numa posição, contando a partir de 0.
Uma posição para lá do fim da lista é um erro.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` procura um valor numa lista.
Se o encontrar, devolve o resto da lista a partir desse valor; caso contrário, devolve `#f`.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Uma lista não vazia conta como verdadeira, por isso o resultado de `member` funciona diretamente como teste em `if` ou `cond`.
Se precisares exatamente de `#t`, converte-o com `(if (member x lst) #t #f)`.

O `member` compara valores com `equal?`, que funciona para números, strings e listas.
Para números, `equal?` também compara a exatidão: `(member 2 '(1.0 2.0 3.0))` é `#f`, apesar de `(= 2 2.0)` ser `#t`.
O [conceito Igualdade][concept-equality] explica o `equal?` e os seus parentes mais rápidos `memv` e `memq`.

## Velocidade

Numa lista, o acesso pela frente é rápido e pelo fim é lento.

- `cons`, `car`, `cdr`, `null?` e `pair?` demoram o mesmo tempo curto numa lista de qualquer comprimento.
- `length`, `reverse`, `list-ref`, `member` e `append` percorrem a lista, por isso demoram mais tempo quanto maior for a lista.
  O `append` copia todas as listas exceto a última.

Por isso, é habitual construir uma lista acrescentando à frente e invertê-la no fim, se a ordem for importante.

## Leitura adicional

- [Listas e pares em The Scheme Programming Language][web-tspl-lists].
- [Pares][ref-guile-pairs] e [listas][ref-guile-lists] no manual do Guile.
- [Cons][wiki-cons] na Wikipédia.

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
