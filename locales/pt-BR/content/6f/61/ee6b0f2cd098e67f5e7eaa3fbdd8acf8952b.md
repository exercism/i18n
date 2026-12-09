# Sobre

As listas são a estrutura de dados central do Scheme, como em todo Lisp: o nome Lisp vem de "processamento de listas".
O próprio código Scheme é escrito como listas, como os parênteses sugerem.

## Pares

Uma lista é construída a partir de [pares][ref-r6rs-pairs-lists].
Um par guarda dois valores e é criado com `cons`.
`car` retorna o primeiro valor de um par, e `cdr` (pronuncia-se "could-er") retorna o segundo.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Um par sozinho aparece com um ponto entre os dois valores.
Os nomes estranhos `car` e `cdr` vêm [do computador para o qual o Lisp foi escrito pela primeira vez][wiki-car-cdr].

## Listas

Uma lista é uma corrente de pares.
O `car` de cada par guarda um elemento, e o `cdr` guarda o resto da lista.
A corrente termina com a lista vazia, escrita `'()` (o apóstrofo é explicado mais adiante).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Essa estrutura é uma [lista simplesmente encadeada][wiki-linked-list].
Uma corrente que termina com `'()` é chamada de *lista própria* e aparece sem pontos.
Tudo neste conceito trata de listas próprias.

### Criando listas

Montar uma lista a partir de pares é trabalhoso, então existem dois jeitos mais curtos.

`list` recebe qualquer número de argumentos e retorna uma lista com os valores deles:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Um apóstrofo `'` antes de uma lista a escreve literalmente, como dado.
Nada dentro dela é avaliado:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Sem o apóstrofo, `(1 2 3)` tentaria chamar o número `1` como procedimento, o que é um erro.

O apóstrofo é uma forma abreviada da forma especial [`quote`][ref-r6rs-quote], que será discutida no [conceito de símbolos][concept-symbols].

Nenhum dos procedimentos deste conceito altera uma lista: todos retornam uma lista nova, ou parte de uma lista que já existe.

Uma lista escrita com apóstrofo é uma constante e nunca deve ser alterada no lugar por procedimentos como `set-car!` (do [conceito de listas de associação][concept-association-lists]).

Uma lista pode guardar qualquer mistura de valores, incluindo outras listas:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Adicionando à frente

`cons` adiciona um elemento à frente de uma lista, sem alterar a original:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

Isso é rápido, porque cria apenas um par novo, qualquer que seja o tamanho da lista.
A lista nova compartilha os outros pares com a antiga.

Repare na ordem dos argumentos: o elemento novo vem primeiro.
Se o primeiro argumento for ele mesmo uma lista, ele passa a ser um único elemento do resultado:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Desmontando listas

Em uma lista, `car` retorna o primeiro elemento e `cdr` retorna o resto da lista.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

A lista vazia não tem primeiro elemento nem resto, então `(car '())` e `(cdr '())` são erros.

As combinações de `car` e `cdr` têm nomes próprios, lidos da direita para a esquerda.
Por exemplo, `cadr` é o `car` do `cdr`, ou seja, o segundo elemento.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

O R6RS define esses nomes para até quatro letras entre o `c` e o `r`, como `cadddr`.

### Testando listas

`null?` testa se a lista está vazia, e `pair?` testa se algo é um par, que é o que toda lista não vazia é.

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

`'()` não é falso: no Scheme, só `#f` é falso.
Para testar se uma lista está vazia, use `null?`.

## Procedimentos com listas

Estes são alguns dos procedimentos de lista mais úteis do R6RS.
A maioria está na [biblioteca base][ref-r6rs-pairs-lists], e `member` está nos [utilitários de lista][ref-r6rs-list-utilities].

`length` conta os elementos de uma lista.
Uma lista dentro de uma lista conta como um elemento.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` junta qualquer número de listas em uma só.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` retorna uma lista com os elementos na ordem inversa.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` retorna o elemento em uma posição, contando a partir de 0.
Uma posição além do fim da lista é um erro.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` procura um valor em uma lista.
Se encontrar, retorna o resto da lista a partir desse valor; caso contrário, retorna `#f`.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Uma lista não vazia conta como verdadeira, então o resultado de `member` funciona direto como teste em `if` ou `cond`.
Se você precisa exatamente de `#t`, converta com `(if (member x lst) #t #f)`.

`member` compara valores com `equal?`, que funciona para números, strings e listas.
Para números, `equal?` também compara a exatidão: `(member 2 '(1.0 2.0 3.0))` é `#f`, embora `(= 2 2.0)` seja `#t`.
O [conceito de igualdade][concept-equality] explica `equal?` e seus parentes mais rápidos `memv` e `memq`.

## Desempenho

Uma lista é rápida de usar pela frente e lenta de usar pelo fim.

- `cons`, `car`, `cdr`, `null?` e `pair?` levam o mesmo tempo curto em uma lista de qualquer tamanho.
- `length`, `reverse`, `list-ref`, `member` e `append` percorrem a lista, então levam mais tempo em uma lista mais longa.
  `append` copia todas as listas, exceto a última.

Por isso é comum construir uma lista adicionando à frente e invertê-la no final, se a ordem importar.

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
