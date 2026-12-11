# Über

Die meisten Sprachen geben einen einzelnen Wert von einer Funktion zurück.
Um mehrere zurückzugeben, packen sie diese in ein Tupel, ein Array oder ein Objekt, das der Aufrufer anschließend entpackt.

Scheme kann das auch, mit einer Liste oder einem Paar.
Es kann aber auch mehrere Werte direkt zurückgeben, ohne eine Datenstruktur zu bauen, die sie aufnimmt.
Die Werte kommen als einzelne Werte an, und der Aufrufer gibt jedem einen Namen.

## Mehrere Werte zurückgeben

`values` gibt alle seine Argumente als einzelne Werte zurück:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

In der REPL geben sowohl Guile als auch Chez Scheme jeden Wert in einer eigenen Zeile aus.
In Guile sieht das so aus:

```text
$1 = 1
$2 = 4
```

`(values x)` mit einem Argument ist dasselbe wie `x`, und `(values)` ohne Argumente gibt überhaupt keine Werte zurück.

## Mehrere Werte empfangen

Ein Prozeduraufruf, der mehrere Werte zurückgibt, kann nicht dort verwendet werden, wo ein einzelner Wert erwartet wird, etwa als Argument einer anderen Prozedur oder in einem `let`.
Stattdessen gibt es in R6RS Formen, die diese Werte entgegennehmen.

### `let-values`

`let-values` ist wie `let`, aber jede Bindung hat eine Liste von Namen, einen für jeden Wert:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Achte auf die runden Klammern.
Die Bindungen sind eine Liste, wie in `let`; jede Bindung ist eine Liste aus den Namen und dem Ausdruck; und die Namen sind ebenfalls eine Liste.
Eine einzelne Bindung beginnt also mit drei öffnenden Klammern.

Es kann mehrere Bindungen geben, und jede kann beliebig viele Namen haben:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Wie bei den Parametern eines `lambda` aus dem [Lambda-Konzept][concept-lambda] sammelt ein Punkt vor dem letzten Namen die übrigen Werte zu einer Liste, und ein einzelner Name ohne Klammern sammelt sie alle ein:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

Die Anzahl der Namen muss zur Anzahl der Werte passen, außer wenn ein Punkt vorhanden ist.
Zu viele oder zu wenige Werte sind ein Fehler, sowohl in Guile als auch in Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` wertet alle Ausdrücke aus, bevor es Namen bindet, wie `let`.
`let*-values` bindet sie nacheinander, wie `let*`, sodass spätere Ausdrücke frühere Namen verwenden können:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` ist die grundlegende Form, auf der die anderen aufbauen.
Sie nimmt zwei Prozeduren entgegen: einen *Produzenten*, den sie ohne Argumente aufruft, und einen *Konsumenten*, den sie mit den Werten, die der Produzent zurückgibt, als Argumenten aufruft:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

`list` als Konsumenten zu übergeben ist ein schneller Weg, jeden Wert zu sehen, den eine Prozedur zurückgibt.
`let-values` ist normalerweise leichter zu lesen, weil die Namen direkt neben den Werten stehen.

## Eingebaute Prozeduren, die mehrere Werte zurückgeben

R6RS hat einige davon.
`partition` stammt aus dem [Konzept der Prozeduren höherer Ordnung][concept-higher-order-procedures], und `hashtable-entries` aus dem [Konzept der Hash-Tabellen][concept-hash-tables].

| Prozedur            | Gibt zurück                                               | Beispiel                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | die Ergebnisse von `div` und `mod`                       | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | die Ergebnisse von `div0` und `mod0`                     | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | die ganzzahlige Quadratwurzel und den Rest               | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | die Elemente, die einen Test bestehen, und die, die ihn nicht bestehen | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | die Schlüssel einer Hash-Tabelle und die Werte in derselben Reihenfolge | zwei Vektoren                  |

`div-and-mod` liefert in einem Aufruf die Ergebnisse von `div` und `mod`; beide stammen aus dem [Konzept der Zahlen][concept-numbers].
Beides auf einmal zu berechnen ist günstiger, als `div` und `mod` getrennt aufzurufen.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` gibt die größte ganze Zahl zurück, deren Quadrat nicht größer als ihr Argument ist, sowie die Differenz:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Werte oder eine Liste?

Wenn eine Prozedur mehrere Werte zurückgibt, sagt das dem Leser, dass sie immer genau so viele zurückgibt, jeden mit seiner eigenen Bedeutung.
Eine Liste sagt, dass es beliebig viele sein können, alle von derselben Art.

Werte vermeiden außerdem, eine Liste nur zu bauen, um sie anschließend wieder auseinanderzunehmen.

Werte können aber nicht gespeichert, in eine Liste gesteckt oder als ein Argument weitergegeben werden.
Wenn die Ergebnisse zusammengehalten werden müssen, etwa in einer Ergebnistabelle, gib eine Liste oder einen Datensatz zurück, wie im [Konzept der Datensätze][concept-records] beschrieben.

Um Werte in eine Liste umzuwandeln, verwende `list` als Konsumenten von `call-with-values`.
Um eine Liste in Werte umzuwandeln, verwende `apply` aus dem [Konzept der Prozeduren höherer Ordnung][concept-higher-order-procedures] mit `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Wo sich Guile und Chez Scheme unterscheiden

R6RS besagt, dass es ein Fehler ist, mehrere Werte dort zurückzugeben, wo einer erwartet wird, lässt den Implementierungen aber freie Hand.

Guile behält stillschweigend den ersten Wert und verwirft den Rest:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme meldet einen Fehler:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Code, der in Guile läuft, kann also in Chez Scheme fehlschlagen.
Verlass dich nicht auf das Verhalten von Guile: Empfange die Werte mit `let-values` oder `call-with-values`.

Mitten in einem Rumpf, wo das Ergebnis verworfen wird, sind mehrere Werte in beiden in Ordnung:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Über R6RS hinaus

`define-values` definiert einen Namen für jeden Wert, auf der obersten Ebene oder am Anfang eines Rumpfs:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Es funktioniert sowohl in Guile als auch in Chez Scheme und ist Teil von R7RS, einer späteren Version des Scheme-Standards, aber nicht von R6RS.

`receive` aus [SRFI-8][web-srfi-8] bindet die Werte eines einzelnen Ausdrucks:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile benötigt davor `(use-modules (srfi srfi-8))`, und Chez Scheme hat es nicht.

## Weiterführende Literatur

- [Kontrollfunktionen][ref-r6rs-control] in R6RS, für `values` und `call-with-values`, und [Bindungskonstrukte][ref-r6rs-binding] für `let-values` und `let*-values`.
- [Mehrere Werte][web-tspl-values] in The Scheme Programming Language.
- [Mehrere Werte][ref-guile-values] im Guile-Handbuch.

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
