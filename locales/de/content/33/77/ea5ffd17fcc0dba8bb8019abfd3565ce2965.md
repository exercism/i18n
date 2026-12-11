# Anleitung

Ein neuer Poesieclub hat in der Stadt eröffnet, und du überlegst, hinzugehen.
Weil es in der Vergangenheit Vorfälle gab, hat der Club eine ganz besondere Einlasspolitik, die du beherrschen musst, bevor du einen Eintritt versuchst.

Der Poesieclub hat zwei Türen, eine Vordertür und eine Hintertür, und beide sind bewacht.
Um hineinzukommen, musst du das Passwort des Tages herausfinden.

Das Passwort basiert immer auf einem Gedicht und lässt sich in zwei Schritten herleiten:

1. Der Wächter trägt das Gedicht Zeile für Zeile vor, und du antwortest jeweils mit einem passenden Buchstaben dieser Zeile.
2. Der Wächter sagt dir nun alle Buchstaben auf einmal, mit denen du geantwortet hast, und du musst sie in einem bestimmten Format auf ein Blatt Papier schreiben.

Die Einzelheiten hängen davon ab, durch welche Tür du hineinwillst.

## 1. Ermittle den ersten Buchstaben eines Satzes

Um die Buchstaben für das Passwort der Vordertür zu bestimmen, antwortest du mit dem ersten Buchstaben jeder Zeile des Gedichts, das der Wächter dir vorträgt.

Damit am Ende ein schönes Passwort herauskommt, verwenden die Mitglieder des Poesieclubs gern **Akrosticha**.
Das heißt, dass die ersten Buchstaben der Sätze ein Wort ergeben.
Hier ist ein Beispiel von einem ihrer Lieblingsautoren, Michael Lockwood:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Wenn der Wächter `Stands so high` vorträgt, antwortest du mit `S`.
Wenn der Wächter `Huge hooves too` vorträgt, antwortest du mit `H`.

Definiere die Prozedur `frontDoorResponse`, die eine Zeile des Gedichts als Argument nimmt und das erste Zeichen dieser Zeile zurückgibt.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Schreibe ein Wort groß

Jetzt, wo du alle richtigen Buchstaben hast, musst du nur noch das Wort richtig großschreiben, um das Passwort für die Vordertür zu erhalten.

Definiere die Prozedur `frontDoorPassword`, die einen String (die gesammelten Buchstaben aus Aufgabe 1) entgegennimmt und ihn richtig großgeschrieben zurückgibt: das erste Zeichen groß und alle übrigen Zeichen klein.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Ermittle den letzten Buchstaben eines Satzes

Um die Buchstaben für das Passwort der Hintertür zu bestimmen, antwortest du mit dem letzten Buchstaben jeder Zeile des Gedichts, das der Wächter dir vorträgt.

Die Mitglieder des Poesieclubs sind wirklich schlau.
Das zuvor erwähnte Gedicht ist außerdem ein **Telestichon**, das heißt, auch die letzten Buchstaben der Sätze ergeben ein Wort:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Wenn der Wächter `Stands so high` vorträgt, antwortest du mit `h`.
Wenn der Wächter `Huge hooves too` vorträgt, antwortest du mit `o`.

Beachte, dass der Wächter manchmal stilistische Pausen macht (in Form von Leerraum) am Anfang oder am Ende einer Zeile.
Diese Pausen musst du ignorieren, um den richtigen Buchstaben zu ermitteln.

Definiere die Prozedur `backDoorResponse`, die eine Zeile des Gedichts als Argument nimmt und das letzte Zeichen dieser Zeile zurückgibt, das kein Leerraum ist.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Sei höflich

Um über die Hintertür in den Poesieclub zu kommen, musst du besonders höflich sein.
Für dieses Passwort musst du das Wort also richtig großschreiben und am Ende `", please"` anhängen.

Definiere die Prozedur `backDoorPassword`, die einen String (die gesammelten Buchstaben aus Aufgabe 3) entgegennimmt und die höfliche Version des großgeschriebenen Passworts zurückgibt.

```tcl
backDoorPassword "horse"
# => Horse, please
```
