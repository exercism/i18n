# Hinweise

## Allgemein

- In einer unveränderlichen Klasse gibt es kein `new`.
  `create` beginnt mit einer Variable des Typs `SAME`, die bereits existiert, wie das `create` in der Einführung.
- Die Attributroutine, die einen Wert entgegennimmt, verändert die Variable nicht, auf der sie aufgerufen wird.
  Sie liefert eine neue Peilung, und deshalb ist sie das, was zurückgegeben wird.

## 1. Eine Peilung bestimmen

- `%` bringt eine Zahl in den gültigen Bereich, aber `-10 % 360` ergibt nur deshalb `350`, weil Sathers `%` bei einer positiven rechten Seite nie negativ wird.
  Ein `%` reicht also allein aus, ohne Sonderfall für negative Zahlen.
- Die Nachbedingung steht zwischen dem Rückgabetyp und dem `is`, und `result` ist die Peilung, die zurückgegeben wird.
  Ihre Gradzahl lässt sich wie jedes Attribut daraus lesen.

## 2. Drehen

- Addiere die Drehung zu den Grad und bilde aus der Summe mit `#` eine neue Peilung.
- `create` bringt die Antwort bereits wieder in den gültigen Bereich, du musst dich also nicht darum kümmern, über Norden hinaus zu drehen.

## 3. Vergleichen

- Eine Zeile: Vergleiche die beiden `degrees`.
- Der Typ des Arguments ist `SAME`, und du liest sein Attribut wie gewohnt mit einem Punkt.

## 4. Den Punkt benennen

- Der Trick ist, vor dem Dividieren durch die Größe eines Segments um ein halbes Segment zu verschieben, damit jeder Punkt von seiner *Mitte* aus gemessen wird.
  Dann bringt `%` mit der Anzahl der Punkte das obere Ende des Bereichs wieder auf Nord zurück, sodass 0 für Nord, 1 für Nordost und so weiter herauskommt.
- Dann ein `case` über diese Zahl mit den acht Namen, und ein `else`, das `case` immer braucht, auch wenn die acht Zweige jeden möglichen Wert abdecken.

## 5. Aufschreiben

- `+` verbindet die Teile, aber nur an einen String dürfen Dinge angehängt werden.
  Die Zahl steht hier zuerst, also braucht sie `.str`, damit die Verbindung beginnt.
  `"a" + 1` ist in Ordnung; `1 + "a"` lässt sich nicht kompilieren.
- Rufe `point` auf, statt den Namen noch einmal zu berechnen.
