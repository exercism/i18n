# Ergänzung der Anweisungen

## SNOBOL4-Besonderheiten

Dein Code in `binary-search.sno` wird für jeden Test einmal ausgeführt.
Vor jedem Durchlauf setzt der Test diese Variablen:

- `INPUT.ARRAY`, die sortierte Liste, ein String aus Ganzzahlen, die durch `;` getrennt sind, etwa `1;3;4;6;8;9;11`
- `INPUT.VALUE`, der gesuchte Wert, eine Ganzzahl

Eine leere Liste ist der Null-String.

Schreibe in `RESULT` die Position des Werts in der Liste, als Zahl.
Der erste Eintrag steht an Position 0.

Wenn die Eingabe ungültig ist, schreibe stattdessen diese Fehlermeldung in `RESULT`:

- `value not in array`
