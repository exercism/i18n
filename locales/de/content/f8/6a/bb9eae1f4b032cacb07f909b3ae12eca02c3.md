# Hinweise

## Allgemein

- Lade die Module mit `List = require 'pl.List'`, `Set = require 'pl.Set'` und `tablex = require 'pl.tablex'`.
- Schau dir die [Penlight-Dokumentation][penlight-docs] an.

## 1. Schreibe die Überschrift

- `List` erzeugt eine Liste mit den Methoden `slice`, `map` und `join`.
- `slice` nimmt die erste und die letzte Position, und beide sind enthalten.
- `map` kann eine Funktion verwenden, die den Namen eines Elements liefert.

## 2. Finde die bezahlbaren Artikel

- `filter` behält die Elemente, für die eine Funktion wahr ergibt, und `map` erzeugt die Namen.
- Die Funktion, die du an `filter` gibst, kann das `limit` deiner Funktion verwenden.

## 3. Addiere die Preise

- Nutze `map`, um eine Liste von Preisen zu erzeugen, und `reduce`, um sie zu addieren.
- Prüfe, was `reduce` für eine leere Liste liefert.

## 4. Finde die gemeinsamen Tags

- `Set` erzeugt eine Menge aus einer Liste.
- Einer der Operatoren für Mengen liefert die Werte, die in beiden enthalten sind.

## 5. Sammle alle Tags

- Erzeuge für jedes Element eine Menge und kombiniere sie dann.
- Einer der Operatoren für Mengen liefert die Werte, die in der einen oder in der anderen Menge enthalten sind, und `reduce` kann die Mengen kombinieren.
- Prüfe, was `reduce` für eine leere Liste liefert.

## 6. Prüfe die erforderlichen Tags

- Erzeuge eine Menge aus den gesuchten Tags und eine Menge aus den Tags des Elements.
- Einer der Operatoren für Mengen sagt dir, ob alle Werte der ersten Menge in der zweiten enthalten sind.
- Setze die Mengen in runde Klammern, wie in `Set(wanted)`, wenn auf den Aufruf ein Operator folgt.

## 7. Erstelle eine Momentaufnahme

- `tablex.copy` kopiert nur die oberste Ebene, und die Tabellen darin würden weiterhin geteilt.
- `tablex` hat eine Funktion, die auch die Tabellen darin kopiert.

## 8. Finde die geänderten Felder

- Überlege dir, wie du die Namen der Felder beider Tabellen bekommst, auch der Felder, die hinzugefügt oder entfernt wurden.
- `tablex.keys` liefert die Schlüssel einer Tabelle als `List`.
- `tablex.deepcompare` vergleicht zwei Werte anhand ihres Inhalts, einschließlich der Tabellen darin.
- Eine `List` hat die Methoden `filter` und `sort`, und `sort` gibt die Liste zurück.

## 9. Trage die Standardwerte ein

- `tablex.merge` liefert eine neue Tabelle und ändert die beiden Tabellen nicht.
- Überlege, welche der beiden Tabellen zuletzt kommen muss.
- Ohne `true` als letztes Argument liefert `tablex.merge` nur die Felder, die in beiden Tabellen enthalten sind.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
