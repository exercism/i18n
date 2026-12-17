# Anleitung

Elena ist die neue Qualitätsmanagerin einer Zeitungsfabrik.
Da sie gerade erst in das Unternehmen gekommen ist, hat sie beschlossen, einige Prozesse in der Fabrik zu überprüfen, um zu sehen, was sich verbessern lässt.
Sie hat festgestellt, dass die Techniker viele Qualitätskontrollen von Hand durchführen.
Sie sieht eine gute Gelegenheit für Automatisierung und bittet dich, einen freiberuflichen Entwickler, etwas Software zu schreiben, um die Maschinen zu überwachen.

## 1. Prüfe die Luftfeuchtigkeit des Raums

Deine erste Mission ist es, die Luftfeuchtigkeit im Produktionsraum zu überwachen.
Ein Sensor meldet die Luftfeuchtigkeit des Raums bereits als Prozentsatz.

Definiere die Prozedur `humidity-check`, die den Prozentsatz der Luftfeuchtigkeit entgegennimmt.

- Wenn die Luftfeuchtigkeit über 70 liegt, löse mit `error` einen Fehler aus.
  Als who sollte `'humidity-check` stehen, als einziger Irritant die Luftfeuchtigkeit.
  Die Meldung kannst du frei wählen.
- Andernfalls gib `#t` zurück.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Prüfe auf Überhitzung

Elena ist mit deiner ersten Aufgabe sehr zufrieden und bittet dich, die Temperatur der Maschinen zu überwachen.
Im Gespräch mit einem Techniker namens Greg erfährst du, dass die Techniker sich Sorgen um Überhitzung machen, sobald die Temperatur einer Maschine 500 °C übersteigt.

Jede Maschine hat einen Sensor, der ihre Innentemperatur misst.
Der Sensor ist sehr empfindlich und geht oft kaputt; dann müssen die Techniker ihn austauschen.
Ein defekter Sensor meldet `#f` statt einer Temperatur.

Später musst du auf die beiden Probleme unterschiedlich reagieren, deshalb müssen sie verschiedene Arten von Ausnahmen auslösen.

Definiere die Prozedur `temperature-check`, die die Temperatur entgegennimmt.

- Wenn der Sensor defekt ist, löse mit `assertion-violation` eine Assertion-Verletzung aus, mit `'temperature-check` als who.
- Wenn die Temperatur über 500 liegt, löse mit `error` einen Fehler aus.
  Als who sollte `'temperature-check` stehen, als einziger Irritant die Temperatur.
- Andernfalls gib `#t` zurück.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Definiere einen Maschinenfehler

Wenn eine Maschine Probleme hat, möchtest du eine einzige Ausnahme, die alle Probleme meldet.

Definiere den Record-Typ `machine-error` mit zwei Feldern:

- `humidity-problem`: ein Symbol, das das Feuchtigkeitsproblem benennt, oder `#f`, wenn es keins gibt;
- `temperature-problem`: ein Symbol, das das Temperaturproblem benennt, oder `#f`, wenn es keins gibt.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Überwache die Maschine

Jetzt führe die Prüfungen zusammen.
Definiere die Prozedur `machine-monitor`, die die Luftfeuchtigkeit und die Temperatur entgegennimmt und beide Prüfungen ausführt.

- Das Feuchtigkeitsproblem ist `'humidity-too-high`, wenn `humidity-check` einen Fehler ausgelöst hat, und sonst `#f`.
- Das Temperaturproblem ist `'sensor-broken`, wenn `temperature-check` eine Assertion-Verletzung ausgelöst hat, `'overheating`, wenn es einen Fehler ausgelöst hat, und sonst `#f`.
- Wenn es Probleme gibt, löse einen `machine-error`-Record aus, der beide enthält.
- Wenn alles in Ordnung ist, gib `#t` zurück.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
