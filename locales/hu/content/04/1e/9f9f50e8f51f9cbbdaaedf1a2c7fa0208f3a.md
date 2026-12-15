# Utasítások

A tánccsoport az év végi előadását tervezi: hányféleképpen lehet a táncosokat elrendezni, és hogyan oszlik el a játékidő a felvonások között.

Mind az öt részfeladat a `FORMATION_COUNT` osztályba kerül.

## 1. Hány felállás?

`n` táncost `n` faktoriális számú módon lehet sorba állítani: az első helyre `n` lehetőség van, a következőre `n-1`, és így tovább.
Add vissza ezt `INTI`-ként.
Nulla táncos esetén pontosan egy felállás van: az üres.

```sather
FORMATION_COUNT::line_ups(5)
-- => 120
FORMATION_COUNT::line_ups(20)
-- => 2432902008176640000
```

## 2. Írd ki

Ugyanaz a szám stringként, minden számjegyével.

```sather
FORMATION_COUNT::line_ups_text(25)
-- => "15511210043330985984000000"
```

Egy `INT` nem tudja tárolni ezt a számot, és éppen ez a részfeladat lényege.

## 3. Egy felvonás része

Egy `acts` darab egyenlő felvonásból álló előadásban minden felvonás a játékidő `1/acts` részét kapja.
Add vissza ezt `RAT`-ként.

```sather
FORMATION_COUNT::share(3)
-- => 1/3
```

## 4. Két felvonás együtt

Adj össze két részt, és add vissza pontosan az összeget.

```sather
FORMATION_COUNT::combined(FORMATION_COUNT::share(2), FORMATION_COUNT::share(3))
-- => 5/6
```

## 5. Kitölti a teljes előadást?

Add vissza, hogy egy rész pontosan a teljes előadással egyenlő-e, vagyis pontosan egy-e.

```sather
FORMATION_COUNT::covers_whole_show(#RAT(3, 3))
-- => true
FORMATION_COUNT::covers_whole_show(#RAT(2, 3))
-- => false
```
