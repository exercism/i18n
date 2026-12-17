# Utasítások

Elena egy újsággyár új minőségügyi vezetője.
Mivel nemrég érkezett a céghez, úgy döntött, hogy áttekinti a gyár néhány folyamatát, hogy lássa, min lehetne javítani.
Megtudta, hogy a technikusok sok minőségellenőrzést végeznek kézzel.
Jó lehetőséget lát az automatizálásra, ezért megkér téged, szabadúszó fejlesztőt, hogy írj szoftvert a gépek figyelésére.

## 1. A helyiség páratartalmának ellenőrzése

Az első feladatod a termelőhelyiség páratartalmának figyelése.
Egy érzékelő már jelenti a helyiség páratartalmát százalékban.

Definiáld a `humidity-check` eljárást, amely a páratartalmat százalékban kapja meg.

- Ha a páratartalom meghaladja a 70-et, válts ki hibát az `error` segítségével.
  A who értéke `'humidity-check` legyen, az egyetlen irritant pedig a páratartalom.
  Az üzenetet te választhatod meg.
- Egyébként add vissza a `#t` értéket.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. A túlmelegedés ellenőrzése

Elena nagyon elégedett az első feladatoddal, és megkér, hogy figyeld a gépek hőmérsékletét.
Egy technikussal, Greggel beszélgetve megtudod, hogy ha egy gép hőmérséklete meghaladja az 500°C-ot, a technikusok elkezdenek aggódni a túlmelegedés miatt.

Mindegyik gépnek van egy érzékelője, amely a belső hőmérsékletét méri.
Az érzékelő nagyon érzékeny, és gyakran elromlik, ilyenkor a technikusoknak ki kell cserélniük.
A tönkrement érzékelő hőmérséklet helyett `#f` értéket jelent.

Később másképp kell majd reagálnod a két problémára, ezért a két ellenőrzésnek különböző típusú kivételt kell dobnia.

Definiáld a `temperature-check` eljárást, amely a hőmérsékletet kapja meg.

- Ha az érzékelő tönkrement, az `assertion-violation` segítségével válts ki állítássértést, a who értékeként pedig `'temperature-check` szerepeljen.
- Ha a hőmérséklet meghaladja az 500-at, válts ki hibát az `error` segítségével.
  A who értéke `'temperature-check` legyen, az egyetlen irritant pedig a hőmérséklet.
- Egyébként add vissza a `#t` értéket.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Gépihiba-típus definiálása

Ha egy gépnek problémái vannak, egyetlen kivételt szeretnél, amely mindegyiket jelenti.

Definiáld a `machine-error` rekordtípust két mezővel:

- `humidity-problem`: a páratartalom-problémát megnevező szimbólum, vagy `#f`, ha nincs ilyen;
- `temperature-problem`: a hőmérséklet-problémát megnevező szimbólum, vagy `#f`, ha nincs ilyen.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. A gép figyelése

Most kapcsold össze az ellenőrzéseket.
Definiáld a `machine-monitor` eljárást, amely a páratartalmat és a hőmérsékletet kapja meg, és lefuttatja mindkét ellenőrzést.

- A páratartalom-probléma `'humidity-too-high`, ha a `humidity-check` hibát váltott ki, egyébként `#f`.
- A hőmérséklet-probléma `'sensor-broken`, ha a `temperature-check` állítássértést váltott ki, `'overheating`, ha hibát váltott ki, egyébként pedig `#f`.
- Ha bármilyen probléma van, válts ki egy `machine-error` rekordot, amely mindkettőt tartalmazza.
- Ha minden rendben van, add vissza a `#t` értéket.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
