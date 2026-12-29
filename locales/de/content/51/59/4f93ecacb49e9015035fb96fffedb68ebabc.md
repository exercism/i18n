# Anhang zu den Anweisungen

## Wie diese Übung in Python umgesetzt ist

`jigsaw_data(puzzle)` soll ein `dict` mit den bekannten Puzzle-Details annehmen und ein `dict` mit allen sieben oben aufgeführten Feldern zurückgeben.
Verwende den Schlüssel `aspect_ratio` für das Seitenverhältnis, das als **_Gleitkommazahl_** dargestellt wird.
Fehlende Felder werden aus dem übergebenen `dict` weggelassen.

Zum Beispiel:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

Die Reihenfolge der Felder im `dict` spielt keine Rolle.
Die Tests erlauben beim Seitenverhältnis eine absolute Abweichung von bis zu `0.0000001`.

## Fehlermeldungen

Wenn sich aus den gelieferten Angaben kein eindeutiges Puzzle ergibt, sollst du [eine `ValueError` auslösen][value-error] und dabei eine **aussagekräftige Nachricht** angeben:

- Wenn mehr als ein Puzzle zu den gelieferten Angaben passt, löse `ValueError("Insufficient data")` aus.
- Wenn kein Puzzle zu allen gelieferten Angaben passt, löse `ValueError("Contradictory data")` aus.

Ein Puzzle kann zum Beispiel nicht drei Zeilen, vier Spalten und dreizehn Teile haben:

```python
raise ValueError("Contradictory data")
```

Die Tests prüfen die genauen Fehlermeldungen, also sieh dir die erwarteten Ergebnisse sorgfältig an.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
