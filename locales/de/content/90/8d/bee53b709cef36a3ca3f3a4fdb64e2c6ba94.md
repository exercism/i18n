# Hinweise

## Allgemeines

- Jede Prozedur gibt eine Prozedur zurück, deshalb ist ihr Rumpf ein `lambda`.
- Das `lambda` kann die Parameter der umgebenden Prozedur verwenden: Genau das macht es zu einer Closure.
- Eine Transformation gibt ihre neuen Koordinaten als Liste zurück. Du kannst sie mit `car` für die erste und mit dem `car` des `cdr` für die zweite wieder herausnehmen.
  Die `about.md` des [Listenkonzepts][concept-lists] zeigt `cadr`, eine Abkürzung dafür.
- Der [R6RS-Abschnitt über Prozeduren][ref-r6rs-lambda] beschreibt `lambda`.

## 1. Die Koordinaten verschieben

- Das `lambda` nimmt die Koordinaten des Punktes entgegen, die Abstände kommen aus den Parametern von `translate2d` selbst.

## 2. Die Koordinaten skalieren

- Das ist genauso aufgebaut wie Aufgabe 1, nur mit einer anderen Berechnung.

## 3. Zwei Transformationen kombinieren

- `f` und `g` sind Prozeduren, deshalb kann das `lambda` sie aufrufen.
- `g` nimmt zwei Zahlen entgegen, aber `f` gibt eine Liste mit zwei Zahlen zurück.
- Mit einem `let` kannst du dem Ergebnis von `f` einen Namen geben, damit du die Koordinaten daraus holen kannst.

## 4. Formen auf der Zeichenfläche halten

- Mit `let*` kannst du dem Ergebnis von `f` einen Namen geben und danach jeder einzelnen Koordinate.
- Ein Vergleich wie `<=` darf mehr als zwei Argumente haben, das macht eine Bereichsprüfung kurz.
- Beide Koordinaten müssen auf der Zeichenfläche liegen, also kombinierst du die beiden Prüfungen mit `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
