# Informazioni

Le liste sono la struttura dati centrale di Scheme, come in ogni Lisp: il nome Lisp deriva da «list processing».
Il codice Scheme è esso stesso scritto come liste, come suggeriscono le parentesi.

## Coppie

Una lista è costruita a partire dalle [coppie][ref-r6rs-pairs-lists].
Una coppia contiene due valori e si crea con `cons`.
`car` restituisce il primo valore di una coppia, mentre `cdr` (che si pronuncia «could-er») restituisce il secondo.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Una coppia da sola viene stampata con un punto tra i suoi due valori.
I nomi curiosi `car` e `cdr` derivano dal [computer su cui Lisp è stato scritto per la prima volta][wiki-car-cdr].

## Liste

Una lista è una catena di coppie.
Il `car` di ogni coppia contiene un elemento, il `cdr` contiene il resto della lista.
La catena termina con la lista vuota, scritta `'()` (il segno di citazione è spiegato più avanti).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Questa struttura è una [lista concatenata semplice][wiki-linked-list].
Una catena che termina con `'()` si chiama *lista propria* e viene stampata senza punti.
Tutto ciò che vedremo in questo concetto riguarda le liste proprie.

### Creare liste

Costruire una lista a partire dalle coppie è noioso, quindi ci sono due modi più brevi.

`list` accetta un numero qualsiasi di argomenti e restituisce una lista dei loro valori:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Un segno di citazione `'` prima di una lista la scrive letteralmente, come dato.
Niente di ciò che contiene viene valutato:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Senza la citazione, `(1 2 3)` proverebbe a chiamare il numero `1` come procedura, il che è un errore.

Il segno di citazione è l'abbreviazione della forma speciale [`quote`][ref-r6rs-quote], di cui parleremo nel [concetto Simboli][concept-symbols].

Nessuna delle procedure di questo concetto modifica una lista: restituiscono tutte una lista nuova, oppure una parte di una lista esistente.

Una lista citata è una costante e non deve mai essere modificata sul posto da procedure come `set-car!` (dal [concetto Liste associative][concept-association-lists]).

Una lista può contenere qualsiasi combinazione di valori, comprese altre liste:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Aggiungere in testa

`cons` aggiunge un elemento in testa alla lista, senza modificare l'originale:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

È un'operazione veloce, perché crea una sola coppia nuova, qualunque sia la lunghezza della lista.
La nuova lista condivide le altre coppie con quella vecchia.

Nota l'ordine degli argomenti: il nuovo elemento viene per primo.
Se il primo argomento è a sua volta una lista, diventa un singolo elemento del risultato:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Scomporre le liste

Su una lista, `car` restituisce il primo elemento e `cdr` restituisce il resto della lista.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

La lista vuota non ha né un primo elemento né un resto, quindi `(car '())` e `(cdr '())` sono errori.

Le combinazioni di `car` e `cdr` hanno nomi propri, che si leggono da destra verso sinistra.
Per esempio, `cadr` è il `car` del `cdr`, cioè il secondo elemento.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS definisce questi nomi fino a quattro lettere tra la `c` e la `r`, come `cadddr`.

### Verificare le liste

`null?` verifica se una lista è vuota, `pair?` verifica se un valore è una coppia, e ogni lista non vuota lo è.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?` verifica se un valore è una lista propria, compresa la lista vuota.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()` non è falso: in Scheme solo `#f` è falso.
Per verificare se una lista è vuota, usa `null?`.

## Procedure sulle liste

Queste sono alcune delle procedure più utili per le liste in R6RS.
La maggior parte si trova nella [libreria di base][ref-r6rs-pairs-lists], mentre `member` è nelle [utilità per le liste][ref-r6rs-list-utilities].

`length` conta gli elementi di una lista.
Una lista dentro un'altra lista conta come un solo elemento.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` unisce un numero qualsiasi di liste in una sola.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` restituisce una lista con gli elementi in ordine inverso.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` restituisce l'elemento in una certa posizione, contando da 0.
Una posizione oltre la fine della lista è un errore.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` cerca un valore in una lista.
Se lo trova, restituisce il resto della lista a partire da quel valore; altrimenti restituisce `#f`.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Una lista non vuota conta come vero, quindi il risultato di `member` funziona direttamente come condizione in `if` o `cond`.
Se ti serve esattamente `#t`, convertilo con `(if (member x lst) #t #f)`.

`member` confronta i valori con `equal?`, che funziona con numeri, stringhe e liste.
Per i numeri, `equal?` confronta anche l'esattezza: `(member 2 '(1.0 2.0 3.0))` dà `#f`, anche se `(= 2 2.0)` dà `#t`.
Il [concetto Uguaglianza][concept-equality] spiega `equal?`, insieme ai suoi parenti più veloci `memv` e `memq`.

## Velocità

Una lista è veloce da usare in testa e lenta da usare in coda.

- `cons`, `car`, `cdr`, `null?` e `pair?` impiegano lo stesso breve tempo su una lista di qualsiasi lunghezza.
- `length`, `reverse`, `list-ref`, `member` e `append` percorrono la lista, quindi impiegano più tempo su una lista più lunga.
  `append` copia tutte le liste tranne l'ultima.

Per questo di solito si costruisce una lista aggiungendo in testa e, se l'ordine conta, la si inverte alla fine.

## Per approfondire

- [Liste e coppie in The Scheme Programming Language][web-tspl-lists].
- [Coppie][ref-guile-pairs] e [liste][ref-guile-lists] nel manuale di Guile.
- [Cons][wiki-cons] su Wikipedia.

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
