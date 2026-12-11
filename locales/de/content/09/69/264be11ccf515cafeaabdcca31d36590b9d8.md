# Einführung

Ein String (Zeichenkette) ist eine Folge von **Bytes**.
Bei einfachen englischen Buchstaben entspricht ein Byte einem Zeichen.
Die meisten anderen Zeichen wie `é`, `世` oder `🌙` brauchen mehr als ein Byte.

## Bytes und Codepunkte

Unicode gibt jedem Zeichen eine Zahl, seinen **Codepunkt**.
`A` ist 65, `é` ist 233 und `世` ist 19990.

**UTF-8** ist die übliche Art, diese Zahlen als Bytes zu speichern.
Jeder Codepunkt belegt zwischen einem und vier Bytes.

Der Operator `#` und die String-Methoden, die du schon kennst, arbeiten mit Bytes, nicht mit Zeichen:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse` hat dasselbe Problem: Es dreht die Bytes um und bringt damit jedes Mehrbyte-Zeichen durcheinander.

## Die `utf8`-Bibliothek

Die in Lua eingebaute `utf8`-Bibliothek arbeitet mit Codepunkten.

`utf8.len` zählt sie:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Wenn der String kein gültiges UTF-8 ist (zum Beispiel, wenn ein Zeichen in der Mitte abgeschnitten wurde), gibt `utf8.len` `nil` zurück.

## Zwischen Zeichen und Zahlen umrechnen

`utf8.codepoint text` gibt den Codepunkt des ersten Zeichens zurück.
Um ein anderes Zeichen zu lesen, übergibst du als zweites Argument die Byteposition, an der es beginnt.
`utf8.char` macht das Gegenteil und verwandelt eine oder mehrere Zahlen in einen String:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Alle Zeichen durchlaufen

`utf8.codes` verwendest du in einer `for`-Schleife.
Bei jedem Durchlauf liefert es zwei Werte: die Byteposition, an der ein Zeichen beginnt, und seinen Codepunkt:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Mit `utf8.char code` machst du aus jeder Zahl wieder ein Zeichen.
Wenn du die Position nicht brauchst, nennst du sie `_`.

## Die Bytes eines Zeichens finden

Um einen String nach Zeichen zu zerschneiden, musst du wissen, welche Bytes jedes Zeichen belegt.
`utf8.offset text, n` gibt zwei Zahlen zurück: die erste und die letzte Byteposition des `n`-ten Zeichens.
Eine MoonScript-Funktion kann mehr als einen Wert zurückgeben.
Um beide zu behalten, schreibst du zwei Variablennamen, durch ein Komma getrennt, links von `=`:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Ein negatives `n` zählt von hinten, `-1` ist also das letzte Zeichen.

Um mehrere Zeichen zu nehmen, verwendest du den Anfang des ersten und das Ende des letzten:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Wenn du nur eine Variable angibst, wie bei `start`, bekommst du nur die erste Zahl.

Wenn `n` um eins größer ist als die Anzahl der Zeichen, gibt `utf8.offset` trotzdem eine Zahl zurück: die Position direkt hinter dem Ende des Strings.
Ist `n` größer, gibt es `nil` zurück.
Um zu prüfen, ob Zeichen `n` wirklich existiert, vergleichst du `n` mit `utf8.len text`.
