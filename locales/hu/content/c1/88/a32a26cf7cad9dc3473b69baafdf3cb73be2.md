# Utasítások

Elonnak van egy távirányítós autókból álló gyűjteménye, és ezeket fogod kódban lemodellezni.
Minden autó feltöltött akkumulátorral indul, a gomb minden megnyomásakor egy rögzített távolságot tesz meg, és közben egy kevés energiát veszít.

A modulod egyetlen osztályt ad vissza, a `RemoteControlCar`-t.

## 1. Építs egy autót

Definiáld a `RemoteControlCar` osztályt.
A konstruktora az autó nevét kapja.
Egy új autó a következőket tartalmazza:

- `name`: a konstruktornak átadott név.
- `battery`: `100`, a hátralévő energia százalékos aránya.
- `distance`: `0`, a megtett méterek száma.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Vezesd az autót

Adj hozzá egy `drive` metódust.
Minden hívásra az autó `20` métert tesz meg, és az akkumulátor `1` százalékát használja fel.

Ha az akkumulátorban kevesebb energia maradt, mint amennyit egy vezetés felemészt, az autó nem mozdul, és az akkumulátor sem változik.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Olvasd le a kijelzőket

Adj hozzá egy `display_distance` metódust, ami a `Driven <distance> metres` szöveget adja vissza.

Adj hozzá egy `display_battery` metódust, ami a `Battery at <battery>%` szöveget adja vissza, vagy a `Battery empty` szöveget, ha az akkumulátor szintje `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Szabd testre az autót

A konstruktor kaphat egy opcionális második argumentumot is: egy táblázatot a `speed` és `drain` kulcsokkal.

- A `speed` az a méterben mért távolság, amit az autó minden vezetéskor megtesz.
  Tárold a `speed` mezőben.
  Az alapértéke `20`.
- A `drain` az akkumulátor azon százalékos aránya, amit minden vezetés felemészt.
  Tárold a `drain` mezőben.
  Az alapértéke `1`.

Bármelyik kulcs, vagy akár az egész táblázat is elhagyható.
Frissítsd a `drive` metódust, hogy ezeket a mezőket használja.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Számold meg az autókat

Tartsd nyilván, hány autót építettek már, egy `cars_built` nevű osztálytulajdonságban, ami `0`-ról indul.

Minden autónak legyen egy `serial` mezője: az elsőként épített autó sorozatszáma `1`, a másodiké `2`, és így tovább.

Adj hozzá egy `is_newest` metódust, ami `true` értéket ad vissza, ha ezen autó után már nem építettek másikat, egyébként pedig `false` értéket.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Védd meg az autót egy PIN-kóddal

Adj hozzá egy `set_pin` metódust, ami eltárol egy PIN-kódot az autóhoz, és egy `unlock` metódust, ami kap egy tippet, és `true` értéket ad vissza, ha az megegyezik az autó PIN-kódjával.
Az `unlock` `false` értéket ad vissza, ha a tipp hibás, vagy ha nem állítottak be PIN-kódot.

A PIN-kódnak privátnak kell lennie: nem tárolható az autó vagy az osztály egyetlen mezőjében sem.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Adj ki egy távirányítós gombot

Adj hozzá egy `button` metódust, ami egy függvényt ad vissza.
A függvény argumentum nélküli meghívása azt az autót vezeti, amelyiken a metódust meghívták.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
