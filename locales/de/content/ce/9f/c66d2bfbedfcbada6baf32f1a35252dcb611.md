# Anleitung

Als angehende Magierin muss Elyse ein paar Grundlagen üben.
Sie hat einen Kartenstapel, den sie manipulieren möchte.

Damit es etwas einfacher wird, verwendet sie nur die Karten 1 bis 10, sodass ihr Kartenstapel durch einen Vektor aus Zahlen dargestellt werden kann.
Die Position einer Karte ist ihr Index im Vektor: Position 0 steht für das *unterste* Ende des Stapels, und die letzte Position für das *oberste* Ende.

## 1. Eine Karte aus einem Stapel entnehmen

Um eine Karte auszuwählen, definiere die Prozedur `get-card`, die einen Stapel und eine Position entgegennimmt.
Sie gibt die Karte an dieser Position zurück.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Eine Karte im Stapel austauschen

Zeig etwas Fingerfertigkeit: Definiere die Prozedur `set-card!`, die einen Stapel, eine Position und eine Ersatzkarte entgegennimmt.
Sie verändert den Stapel und setzt die Ersatzkarte an diese Position.
Ihr Rückgabewert spielt keine Rolle.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Einen Stapel Karten herbeizaubern

Lass Karten aus dem Nichts erscheinen: Definiere die Prozedur `make-stack`, die eine Karte und eine Anzahl entgegennimmt.
Sie gibt einen neuen Stapel zurück, der so viele Kopien der Karte enthält.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Den Stapel verzaubern

Elyses Lieblingszauber verdoppelt den Wert jeder Karte.
Definiere die Prozedur `enchant`, die einen Stapel entgegennimmt.
Sie gibt einen neuen Stapel zurück, in dem jede Karte verdoppelt ist, und lässt den ursprünglichen Stapel unverändert.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Die oberste und die unterste Karte tauschen

Definiere die Prozedur `swap-top-and-bottom!`, die einen Stapel mit mindestens einer Karte entgegennimmt.
Sie verändert den Stapel, tauscht seine oberste und unterste Karte und lässt die anderen, wo sie sind.
Ihr Rückgabewert spielt keine Rolle.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Eine Karte finden

Definiere die Prozedur `find-card`, die einen Stapel und eine Karte entgegennimmt.
Sie gibt die Position der Karte zurück oder `#f`, wenn die Karte nicht im Stapel ist.
Kommt die Karte mehr als einmal vor, gibt sie die niedrigste Position zurück.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Die Karten im Stapel addieren

Definiere die Prozedur `stack-total`, die einen Stapel entgegennimmt.
Sie gibt die Summe aller Karten im Stapel zurück, oder 0 für einen leeren Stapel.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
