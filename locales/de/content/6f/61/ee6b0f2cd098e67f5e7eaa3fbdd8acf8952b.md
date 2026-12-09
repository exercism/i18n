# Überblick

Listen sind die zentrale Datenstruktur von Scheme, wie in jedem Lisp: Der Name Lisp kommt von „list processing“.
Scheme-Code selbst wird als Listen geschrieben, wie die Klammern schon vermuten lassen.

## Paare

Eine Liste wird aus [Paaren][ref-r6rs-pairs-lists] aufgebaut.
Ein Paar enthält zwei Werte und wird mit `cons` erzeugt.
`car` gibt den ersten Wert eines Paares zurück und `cdr` (ausgesprochen wie „could-er“) den zweiten.

```scheme
(cons 1 2)        ; => (1 . 2)
(car (cons 1 2))  ; => 1
(cdr (cons 1 2))  ; => 2
```

Ein Paar allein wird mit einem Punkt zwischen seinen beiden Werten ausgegeben.
Die seltsamen Namen `car` und `cdr` stammen von [dem Computer, für den Lisp zuerst geschrieben wurde][wiki-car-cdr].

## Listen

Eine Liste ist eine Kette von Paaren.
Das `car` jedes Paares enthält ein Element und das `cdr` den Rest der Liste.
Die Kette endet mit der leeren Liste, geschrieben `'()` (das Anführungszeichen wird weiter unten erklärt).

```scheme
(cons 1 '())                      ; => (1)
(cons 1 (cons 2 (cons 3 '())))    ; => (1 2 3)
```

Diese Struktur ist eine [einfach verkettete Liste][wiki-linked-list].
Eine Kette, die mit `'()` endet, heißt *echte Liste*, und sie wird ohne Punkte ausgegeben.
In diesem Konzept geht es ausschließlich um echte Listen.

### Listen erzeugen

Eine Liste aus Paaren aufzubauen ist mühsam, deshalb gibt es zwei kürzere Wege.

`list` nimmt beliebig viele Argumente und gibt eine Liste ihrer Werte zurück:

```scheme
(list 1 2 3)                  ; => (1 2 3)
(list 1 (+ 1 1) "three")      ; => (1 2 "three")
(list)                        ; => ()
```

Ein Anführungszeichen `'` vor einer Liste schreibt sie wörtlich als Daten hin.
Nichts darin wird ausgewertet:

```scheme
'(1 2 3)                      ; => (1 2 3)
'(1 (+ 1 1) "three")          ; => (1 (+ 1 1) "three")
```

Ohne das Anführungszeichen würde `(1 2 3)` versuchen, die Zahl `1` als Prozedur aufzurufen, und das ist ein Fehler.

Das Anführungszeichen ist die Kurzform der Spezialform [`quote`][ref-r6rs-quote], die im [Konzept zu Symbolen][concept-symbols] besprochen wird.

Keine der Prozeduren in diesem Konzept verändert eine Liste: Sie geben alle eine neue Liste zurück oder einen Teil einer bestehenden.

Eine zitierte Liste ist eine Konstante und darf niemals von Prozeduren wie `set-car!` (aus dem [Konzept zu Assoziationslisten][concept-association-lists]) an Ort und Stelle verändert werden.

Eine Liste kann eine beliebige Mischung von Werten enthalten, auch andere Listen:

```scheme
(list 1 "two" 3.0 '(4 5))     ; => (1 "two" 3.0 (4 5))
```

### Vorne anhängen

`cons` hängt ein Element vorne an eine Liste an, ohne das Original zu verändern:

```scheme
(define nums '(1 2 3))

(cons 0 nums)  ; => (0 1 2 3)
nums           ; => (1 2 3)
```

Das geht schnell, weil dabei nur ein einziges neues Paar entsteht, egal wie lang die Liste ist.
Die neue Liste teilt ihre übrigen Paare mit der alten.

Achte auf die Reihenfolge der Argumente: Das neue Element kommt zuerst.
Ist das erste Argument selbst eine Liste, wird sie zu einem einzelnen Element des Ergebnisses:

```scheme
(cons '(1 2) '(3 4))  ; => ((1 2) 3 4)
```

### Listen zerlegen

Bei einer Liste gibt `car` das erste Element zurück und `cdr` den Rest der Liste.

```scheme
(car '(1 2 3))  ; => 1
(cdr '(1 2 3))  ; => (2 3)
(cdr '(3))      ; => ()
```

Die leere Liste hat kein erstes Element und keinen Rest, deshalb sind `(car '())` und `(cdr '())` Fehler.

Kombinationen von `car` und `cdr` haben eigene Namen, die von rechts nach links gelesen werden.
Zum Beispiel ist `cadr` das `car` des `cdr` und damit das zweite Element.

```scheme
(cadr '(1 2 3))   ; => 2, the same as (car (cdr '(1 2 3)))
(cddr '(1 2 3))   ; => (3)
(caddr '(1 2 3))  ; => 3
```

R6RS definiert diese Namen für bis zu vier Buchstaben zwischen dem `c` und dem `r`, etwa `cadddr`.

### Listen prüfen

`null?` prüft auf die leere Liste und `pair?` auf ein Paar, und ein Paar ist jede nicht leere Liste.

```scheme
(null? '())       ; => #t
(null? '(1))      ; => #f
(pair? '(1 2))    ; => #t
(pair? '())       ; => #f
```

`list?` prüft auf eine echte Liste, die leere Liste eingeschlossen.

```scheme
(list? '(1 2))     ; => #t
(list? '())        ; => #t
(list? (cons 1 2)) ; => #f
```

`'()` ist nicht falsch: In Scheme ist nur `#f` falsch.
Um zu prüfen, ob eine Liste leer ist, nimmst du `null?`.

## Prozeduren für Listen

Das sind einige der nützlichsten Listenprozeduren in R6RS.
Die meisten stehen in der [Basisbibliothek][ref-r6rs-pairs-lists], und `member` steht in den [Hilfsfunktionen für Listen][ref-r6rs-list-utilities].

`length` zählt die Elemente einer Liste.
Eine Liste innerhalb einer Liste zählt als ein Element.

```scheme
(length '(1 2 3))          ; => 3
(length '())               ; => 0
(length '((1 2) (3 4)))    ; => 2
```

`append` fügt beliebig viele Listen zu einer zusammen.

```scheme
(append '(1 2) '(3 4))        ; => (1 2 3 4)
(append '(1) '(2) '(3 4))     ; => (1 2 3 4)
(append '(1 2) '())           ; => (1 2)
```

`reverse` gibt eine Liste mit den Elementen in umgekehrter Reihenfolge zurück.

```scheme
(reverse '(1 2 3))  ; => (3 2 1)
(reverse '())       ; => ()
```

`list-ref` gibt das Element an einer Position zurück, gezählt ab 0.
Eine Position hinter dem Ende der Liste ist ein Fehler.

```scheme
(list-ref '("x" "y" "z") 0)  ; => "x"
(list-ref '("x" "y" "z") 2)  ; => "z"
```

`member` sucht einen Wert in einer Liste.
Findet es den Wert, gibt es den Rest der Liste ab dieser Stelle zurück; sonst gibt es `#f` zurück.

```scheme
(member 2 '(1 2 3))                                  ; => (2 3)
(member 5 '(1 2 3))                                  ; => #f
(member "Clojure" '("Scheme" "Clojure" "Haskell"))   ; => ("Clojure" "Haskell")
```

Eine nicht leere Liste gilt als wahr, deshalb funktioniert das Ergebnis von `member` direkt als Test in `if` oder `cond`.
Wenn du genau `#t` brauchst, wandelst du es mit `(if (member x lst) #t #f)` um.

`member` vergleicht Werte mit `equal?`, und das funktioniert für Zahlen, Strings und Listen.
Bei Zahlen vergleicht `equal?` auch die Exaktheit: `(member 2 '(1.0 2.0 3.0))` ist `#f`, obwohl `(= 2 2.0)` `#t` ist.
Das [Konzept zur Gleichheit][concept-equality] erklärt `equal?` und seine schnelleren Verwandten `memv` und `memq`.

## Geschwindigkeit

Eine Liste lässt sich von vorne schnell benutzen und von hinten langsam.

- `cons`, `car`, `cdr`, `null?` und `pair?` brauchen bei einer Liste beliebiger Länge gleich wenig Zeit.
- `length`, `reverse`, `list-ref`, `member` und `append` laufen die ganze Liste entlang, brauchen also bei einer längeren Liste länger.
  `append` kopiert jede Liste außer der letzten.

Deshalb baust du eine Liste üblicherweise auf, indem du vorne anhängst, und drehst sie am Ende um, wenn die Reihenfolge wichtig ist.

## Weiterlesen

- [Listen und Paare in The Scheme Programming Language][web-tspl-lists].
- [Paare][ref-guile-pairs] und [Listen][ref-guile-lists] im Guile-Handbuch.
- [Cons][wiki-cons] in der Wikipedia.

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
