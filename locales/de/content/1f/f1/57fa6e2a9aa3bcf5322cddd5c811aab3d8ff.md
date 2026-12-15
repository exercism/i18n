# Hinweise

## Allgemeines

- Jede Routine hier gibt einen Bruch zurück, deshalb wird jede als `: FLTD` deklariert.
- Konstanten in der Arithmetik brauchen denselben Typ: Eine ganze Zahl, die als `FLTD` geschrieben wird, braucht trotzdem ihr `.0d`.

## 1. Eine Oktave höher

- Die doppelte Frequenz ist eine Multiplikation mit einer Konstante vom Typ `FLTD`.

## 2. Eine Oktave tiefer

- Die Hälfte ist eine Division. Anders als bei `/` mit ganzen Zahlen bleibt bei `/` mit `FLTD` der halbe Wert erhalten.

## 3. Genau in der Mitte

- Addiere sie und halbiere das Ergebnis. Die Klammern sind wichtig: `/` wird vor `+` ausgeführt, daher wird ohne Klammern um die Summe nur die zweite Frequenz halbiert.

## 4. Wie weit daneben?

- Subtrahiere die eine von der anderen und entferne dann mit `.abs` ein eventuelles Minuszeichen.
- Klammern wieder: `.abs` muss auf die gesamte Subtraktion angewendet werden, nicht nur auf die zweite Zahl.

## 5. Übungszeit aufteilen

- Die beiden Argumente sind `INT`, und das Ergebnis ist `FLTD`, also muss etwas umgewandelt werden.
- Wandle beide mit `.fltd` um, **bevor** du dividierst. Würdest du zuerst dividieren, ginge der Bruch verloren, und eine Umwandlung danach holt ihn nicht zurück.
