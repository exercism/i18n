# Anleitung

Einer Forschungsorganisation ist aufgefallen, dass einige ihrer jungen Forscherinnen und Forscher in ihren Analysen mit weniger optimalen Methoden arbeiten.
Eine dieser Methoden besteht darin, Wahrscheinlichkeiten sofort in Gleitkommazahlen umzuwandeln, noch bevor weitere Berechnungen angestellt werden.

Die leitenden Forscherinnen und Forscher verwenden in ihren Berechnungen lieber exakte Brüche, die niemals an Genauigkeit verlieren.
Sie möchten wissen, ob die Gewohnheiten der jungen Forscherinnen und Forscher die Ergebnisse ihrer Studien verändert haben.

Es gab zwei Arten von Studien:

- Viele Tests wurden durchgeführt, jeder lieferte eine Erfolgswahrscheinlichkeit, und dann wurde der Mittelwert dieser Wahrscheinlichkeiten berechnet.
- Viele unabhängige Ereignisse wurden untersucht, und die Wahrscheinlichkeit, dass alle von ihnen eintreten, wurde durch Multiplikation ihrer Wahrscheinlichkeiten berechnet.

Die leitenden Forscherinnen und Forscher bitten dich, Prozeduren zu schreiben, die zeigen, ob die Verwendung von Gleitkommazahlen zu Rundungsfehlern geführt hat, und in diesem Fall das exakte Ergebnis liefern.

## 1. Das Verhältnis von Erfolgen zu Versuchen angeben

Definiere die Prozedur `success-ratios`, die zwei gleich lange Listen entgegennimmt, `successes` und `trials`.
An jeder Position enthält `successes` die Anzahl der Erfolge bei der Anzahl der Versuche in `trials`.

Gib eine Liste der exakten Brüche von Erfolgen durch Versuche zurück, in derselben Reihenfolge.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Die Wahrscheinlichkeiten als Gleitkommazahlen bestimmen

Definiere die Prozedur `probabilities`, die dieselben zwei Listen entgegennimmt.
Sie gibt dieselben Brüche wie in Aufgabe 1 zurück, aber als Gleitkommazahlen, so wie die jungen Forscherinnen und Forscher es tun würden.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Den Mittelwert der Wahrscheinlichkeiten prüfen

Definiere die Prozedur `check-mean`, die dieselben zwei Listen entgegennimmt.

Berechne den Mittelwert der exakten Brüche aus Aufgabe 1 und den Mittelwert der Gleitkommazahlen aus Aufgabe 2.
Addiere jeweils alle Zahlen und teile die Summe dann durch ihre Anzahl.

Wandle dann den exakten Mittelwert in eine Gleitkommazahl um und vergleiche ihn mit dem Mittelwert der Gleitkommazahlen.

- Wenn sie gleich sind, gib `#t` zurück.
- Wenn sie sich unterscheiden, gib den exakten Mittelwert zurück.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Die Wahrscheinlichkeit unabhängiger Ereignisse prüfen

Definiere die Prozedur `check-probability`, die dieselben zwei Listen entgegennimmt.

Multipliziere die exakten Brüche aus Aufgabe 1 miteinander und ebenso die Gleitkommazahlen aus Aufgabe 2.
Wandle dann das exakte Produkt in eine Gleitkommazahl um und vergleiche es mit dem Produkt der Gleitkommazahlen.

- Wenn sie gleich sind, gib `#t` zurück.
- Wenn sie sich unterscheiden, gib das exakte Produkt zurück.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Einen einfachen Bruch wiederherstellen

Manche alten Berichte geben nur eine Wahrscheinlichkeit als Gleitkommazahl an, etwa `0.333`, gerundet aus einem Bruch, den die Forscher nicht mehr haben.
Die leitenden Forscherinnen und Forscher möchten einen naheliegenden Bruch wiederherstellen.

Definiere die Prozedur `simplest-ratio`, die eine Gleitkommazahl `probability` und eine exakte `tolerance` entgegennimmt.
Sie gibt den einfachsten exakten Bruch zurück, also den mit dem kleinsten Nenner, der von `probability` um höchstens `tolerance` abweicht.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
