# Anleitung

Elon hat eine Sammlung ferngesteuerter Autos, und du modellierst sie jetzt im Code.
Jedes Auto startet mit vollem Akku, fährt bei jedem Knopfdruck eine feste Strecke und verliert dabei ein wenig Energie.

Dein Modul gibt eine Klasse zurück: `RemoteControlCar`.

## 1. Baue ein Auto

Definiere die Klasse `RemoteControlCar`.
Ihr Konstruktor nimmt den Namen des Autos entgegen.
Ein neues Auto hat:

- `name`: der Name, der dem Konstruktor übergeben wurde.
- `battery`: `100`, der verbleibende Akkustand in Prozent.
- `distance`: `0`, die gefahrene Strecke in Metern.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Fahre das Auto

Füge eine Methode `drive` hinzu.
Jeder Aufruf bewegt das Auto um `20` Meter und verbraucht `1` Prozent des Akkus.

Hat der Akku weniger Energie übrig, als eine Fahrt verbraucht, bewegt sich das Auto nicht und der Akku ändert sich nicht.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Lies die Anzeigen ab

Füge eine Methode `display_distance` hinzu, die `Driven <distance> metres` zurückgibt.

Füge eine Methode `display_battery` hinzu, die `Battery at <battery>%` zurückgibt, oder `Battery empty`, wenn der Akku bei `0` steht.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Passe ein Auto an

Der Konstruktor soll ein optionales zweites Argument annehmen: eine Tabelle mit den Schlüsseln `speed` und `drain`.

- `speed` ist die Anzahl der Meter, die das Auto bei jeder Fahrt zurücklegt.
  Speichere den Wert im Feld `speed`.
  Der Standardwert ist `20`.
- `drain` ist der Prozentsatz des Akkus, den jede Fahrt verbraucht.
  Speichere den Wert im Feld `drain`.
  Der Standardwert ist `1`.

Jeder der beiden Schlüssel oder auch die ganze Tabelle kann weggelassen werden.
Passe `drive` an, sodass die Methode diese Felder verwendet.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Zähle die Autos

Merke dir, wie viele Autos gebaut wurden, und zwar in einer Klasseneigenschaft namens `cars_built`, die bei `0` beginnt.

Gib jedem Auto ein Feld `serial`: Das erste gebaute Auto hat die Seriennummer `1`, das zweite die Nummer `2` und so weiter.

Füge eine Methode `is_newest` hinzu, die `true` zurückgibt, wenn nach diesem Auto kein weiteres gebaut wurde, und sonst `false`.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Schütze das Auto mit einer PIN

Füge eine Methode `set_pin` hinzu, die eine PIN für das Auto speichert, und eine Methode `unlock`, die einen Tipp entgegennimmt und `true` zurückgibt, wenn er mit der PIN des Autos übereinstimmt.
`unlock` gibt `false` zurück, wenn der Tipp falsch ist oder wenn keine PIN gesetzt wurde.

Die PIN muss privat sein: Sie darf in keinem Feld des Autos oder der Klasse gespeichert werden.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Gib einen Knopf der Fernbedienung aus

Füge eine Methode `button` hinzu, die eine Funktion zurückgibt.
Wird diese Funktion ohne Argumente aufgerufen, fährt sie das Auto, für das die Methode aufgerufen wurde.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
