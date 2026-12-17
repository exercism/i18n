# Hinweise

## Allgemein

- Positionen zählen ab 0, die oberste Karte eines Stapels der Länge `n` liegt also bei Position `n - 1`.
- Eine Prozedur, deren Name auf `!` endet, verändert den Stapel, der ihr übergeben wird, und ihr Rückgabewert spielt keine Rolle.
- [Vektoren][ref-r6rs-vectors] in R6RS beschreibt jede Vektorprozedur.

## 1. Eine Karte von einem Stapel holen

- Eine Prozedur gibt das Element an einem Index zurück.

## 2. Eine Karte im Stapel austauschen

- Eine Prozedur ändert das Element an einem Index direkt im Stapel.

## 3. Einen Kartenstapel herbeizaubern

- Eine der Prozeduren, die einen Vektor erzeugen, nimmt eine Länge und einen Wert entgegen, mit dem sie ihn füllt.
  Achte auf die Reihenfolge ihrer Argumente.

## 4. Den Stapel verzaubern

- Welche Prozedur erzeugt einen neuen Vektor, indem sie eine Prozedur für jedes Element eines anderen aufruft?

## 5. Die oberste und die unterste Karte tauschen

- Sobald du eine der beiden Positionen setzt, ist die Karte, die dort lag, weg. Speichere sie also zuerst.
- `let` oder `let*` können der obersten Position und der gespeicherten Karte einen Namen geben.

## 6. Eine Karte finden

- Ein benanntes `let` kann über die Positionen laufen, beginnend bei 0.
- Die Schleife braucht zwei Möglichkeiten aufzuhören: wenn sie die Karte findet, und wenn ihr die Positionen ausgehen.
  Prüfe zuerst, ob die Positionen ausgehen, damit `vector-ref` nie eine Position hinter dem Ende bekommt.

## 7. Den Stapel aufsummieren

- Ein Vektor lässt sich in eine Liste umwandeln, und das [Konzept Höherwertige Prozeduren][concept-higher-order-procedures] hat gezeigt, wie man eine Liste aufsummiert.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
