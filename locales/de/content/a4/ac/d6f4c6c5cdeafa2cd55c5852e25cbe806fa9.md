# Hinweise

## Allgemein

- Jede Aufgabe vergleicht einen Wert mit einer festen Liste, und dafür ist `case` da.
- Jedes `case` braucht ein `else`, auch wenn die Zweige darüber vollständig aussehen.
  Ohne `else` bleibt das Programm bei einem Wert stehen, der zu nichts passt.

## 1. Der Fahrpreis für eine Zone

- Drei `when`-Zweige und ein `else`.
  Das `else` deckt jede Zahl ab, die keine Zone ist.
- Zone 0 und eine unbekannte Zone kosten beide nichts, sind aber verschiedene Fälle; wenn du sie als getrennte Zweige schreibst, sagst du damit, was gemeint ist.

## 2. Welche Art von Ticket?

- Zwei der Buchstaben ergeben dieselbe Antwort, also teilen sie sich einen Zweig und werden mit einem Komma getrennt aufgeführt.
- Einfache Anführungszeichen: Das Argument ist ein `CHAR`, kein `STR`.

## 3. Welche Art von Tag?

- Zwei Zweige, einer listet zwei Tage auf, der andere fünf.
- Strings vergleicht man mit `=` genauso wie Zahlen, deshalb funktionieren sie unverändert in einem `case`.

## 4. Die Tagesobergrenze

- Du hast schon eine Routine, die aus einem Tag eine Art von Tag macht.
  Ruf sie auf und wende dann `case` auf die Antwort an.
- So steht die Liste der Tage nur einmal da.
  Sie hier zu wiederholen, ist der Fehler, auf den diese Aufgabe abzielt.
