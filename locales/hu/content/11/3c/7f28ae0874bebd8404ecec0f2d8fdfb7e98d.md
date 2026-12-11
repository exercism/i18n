# Tippek

## Általános

- Az osztályt így definiáld: `oo::class create RemoteControlCar { ... }`.
- Minden objektumnak saját névtere van, ezért ha a `constructor` és a `method` törzsén belül a `variable` utasítást használod, az egyes autók állapota külön marad.
- A részletekért lásd a [Tcl oo::class kézikönyvét][class-man], a [Tcl my kézikönyvét][my-man] és a [Tcl self kézikönyvét][self-man].

## 1. Hozz létre egy vadonatúj távirányítós autót

- A `constructor {} { ... }` blokkot a `RemoteControlCar` osztály törzsén belül deklarálod; ez automatikusan lefut, amikor egy autót a `new` vagy a `create` paranccsal hozol létre.
- A `variable` elfogad egy opcionális kezdőértéket (`variable name value`), így a konstruktoron belül egyetlen paranccsal deklarálhatod és inicializálhatod az egyes példányváltozókat.

## 2. Jelenítsd meg a megtett távolságot

- A metódusok nem látják automatikusan a konstruktorban deklarált példányváltozókat; a `distanceDisplay` metóduson belül a `variable` utasítással kapcsold be a `distance` változót a metódus scope-jába.
- Miután összekapcsoltad, illeszd be a feladatleírásban szereplő megjelenítendő stringbe.

## 3. Jelenítsd meg az akkumulátor töltöttségi szintjét

- A `battery` változót ugyanúgy kapcsold be a `batteryDisplay` metódusba a `variable` utasítással, ahogy a `distance` esetében tetted.
- Először egy feltétellel kezeld a lemerült akkumulátor esetét, egyébként pedig formázd a hátralévő százalékot (a `${battery}`-hez hasonló kapcsos zárójelek tisztán elválasztják a változó nevét a mögötte álló `%`-tól).

## 4. Vezesd az autót

- A `method drive {}` blokkban a `variable` utasítással kapcsold be a `battery` és a `distance` változót is.
- A frissítéseket az `if {$battery > 0}` feltétellel védd, a `distance` és a `battery` frissítéséhez pedig az `incr` parancsot használd.

## 5. Jelentsd az állapotot és az objektum identitását

- Egy metóduson belül a `my` az aktuális objektum egy másik metódusát hívja meg, így a `status` újra felhasználhatja a `distanceDisplay` és a `batteryDisplay` metódust, és összevonhatja az eredményeiket.
- Argumentumok nélkül meghívva a `self` az aktuális objektum parancsnevét adja vissza, amit a `carName` közvetlenül visszaadhat.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
