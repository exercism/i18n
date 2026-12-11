# Hinweise

## Allgemein

- Definiere die Klasse mit `oo::class create RemoteControlCar { ... }`.
- Jedes Objekt hat seinen eigenen Namespace. Wenn du `variable` im Rumpf von `constructor` und `method` verwendest, bleibt der Zustand jedes Autos getrennt.
- Alle Details findest du im [Tcl-Handbuch zu oo::class][class-man], im [Tcl-Handbuch zu my][my-man] und im [Tcl-Handbuch zu self][self-man].

## 1. Erstelle ein fabrikneues ferngesteuertes Auto

- Deklariere `constructor {} { ... }` im Rumpf der Klasse `RemoteControlCar`. Er läuft automatisch, wenn ein Auto mit `new` oder `create` erzeugt wird.
- `variable` akzeptiert einen optionalen Startwert (`variable name value`). So kannst du jede Instanzvariable im Konstruktor mit einem einzigen Befehl deklarieren und initialisieren.

## 2. Zeige die gefahrene Strecke an

- Methoden sehen Instanzvariablen, die im Konstruktor deklariert wurden, nicht automatisch. Binde `distance` mit `variable` in `distanceDisplay` an den Gültigkeitsbereich der Methode.
- Sobald sie gebunden ist, setze sie in den Ausgabestring ein, der in der Aufgabenstellung beschrieben ist.

## 3. Zeige den Batteriestand in Prozent an

- Binde `battery` mit `variable` in `batteryDisplay` ein, genau wie du es mit `distance` gemacht hast.
- Prüfe zuerst mit einer Bedingung den Fall der leeren Batterie und formatiere sonst den verbleibenden Prozentwert (geschweifte Klammern wie `${battery}` trennen den Variablennamen klar vom folgenden `%`).

## 4. Fahre das Auto

- Binde `battery` und `distance` in `method drive {}` mit `variable` ein.
- Sichere die Aktualisierungen mit `if {$battery > 0}` ab und aktualisiere `distance` und `battery` mit `incr`.

## 5. Melde Status und Objektidentität

- Innerhalb einer Methode ruft `my` eine andere Methode des aktuellen Objekts auf. So kann `status` `distanceDisplay` und `batteryDisplay` wiederverwenden und ihre Ergebnisse kombinieren.
- Ohne Argumente aufgerufen gibt `self` den Befehlsnamen des aktuellen Objekts zurück, den `carName` direkt zurückgeben kann.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
