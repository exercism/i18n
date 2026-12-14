# Utasítások

A barátod, Linus mozdonyvezető, aki tehervonatokat vezet a városok között.
Bár a vonatok kezelésében lenyűgöző, a logisztikához és a számítógépekhez nem igazán ért.
Szeretné igénybe venni a programozási segítségedet a vonat részleteinek rendszerezéséhez és az útvonaladatok hibáinak kijavításához.

~~~~exercism/note
Ez a feladat könnyedén megoldható szeleteléssel, indexeléssel és különféle `dict` metódusokkal.
Mi azonban szeretnénk, ha az alábbi részfeladatok megoldása során a csomagolást, kicsomagolást és a többszörös értékadást gyakorolnád.
~~~~

## 1. Készíts listát az összes vagonról

A barátod nyomon követte az egyes vagonok azonosítóját (ID), de soha nem tudja biztosan, hogy a rendszernek egy adott pillanatban hány vagont kell feldolgoznia.
A logisztikai program többi része számára sokkal egyszerűbb lenne, ha ezek az adatok egy egységes `list`-be csomagolva lennének.

Készíts egy `get_list_of_wagons()` függvényt, amely tetszőleges számú vagonazonosítót fogad el.
Minden azonosító egy pozitív egész szám lesz.
A függvény ezután `return`-nel adja vissza a kapott azonosítókat egyetlen `list`-ként.

```python
>>> get_list_of_wagons(1, 7, 12, 3, 14, 8, 5)
[1, 7, 12, 3, 14, 8, 5]
```

## 2. Javítsd a vagonok listáját

Ezen a ponton kezded megismerni az adatokat, és azt, hogyan használják őket a logisztikai programban.
Az azonosítórendszer a mozdonynak mindig az **1** azonosítót adja, a vonat többi vagonja pedig egy véletlenszerűen választott, **1**-nél nagyobb azonosítót kap.

A barátodnak két új vagont kellett a vonathoz kapcsolnia, de elfelejtette frissíteni a rendszert!
Most a mozdony (ID 1) a `list` _harmadik_ helyén van.
A két új vagont a `list` végére kell mozgatni, különben felborul a sorrend.

Hogy még bonyolultabb legyen, a barátod épp felfedezett egy második `list`-et, amely látszólag hiányzó vagonazonosítókat tartalmaz.
Csak arra emlékszik, hogy miután az új vagonokat átmozgatták, a második `list`-ből származó azonosítókat közvetlenül a kijelölt mozdony után kell elhelyezni.

Linus nagyon hálás lenne neked, amiért kijavítod a hibáit, és egyesíted az adatokat.

Készíts egy `fix_list_of_wagons()` függvényt, amely két `lists`-et fogad, amelyek vagonazonosítókat tartalmaznak.
Helyezze át az első `list` első két elemét a végére, és szúrja be a második `list` értékeit a mozdony azonosítója (**1**) mögé (_annak jobb oldalára_).
A függvény ezután `return`-nel adja vissza a módosított `list`-et.

```python
>>> fix_list_of_wagons([2, 5, 1, 7, 4, 12, 6, 3, 13], [3, 17, 6, 15])
[1, 3, 17, 6, 15, 7, 4, 12, 6, 3, 13, 2, 5]
```

## 3. Add hozzá a hiányzó megállókat

Most, hogy minden vagonadat helyes, Linus szeretné, ha frissítenéd a rendszer útvonalinformációit.
Egy szállítási útvonalon a vonat néhány különböző állomáson is megállhat, hogy árut vegyen fel és/vagy tegyen le.
Minden út során eltérő számú ilyen közbenső átadási pont lehet.
A barátod szeretné, ha frissítenéd a rendszer útválasztási `dict`-jét bármilyen hiányzó/további átadási információval.

Készíts egy `add_missing_stops()` függvényt, amely egy útválasztási `dict`-et fogad, majd tetszőleges számú kulcsszóargumentumot.
Ezek az argumentumok lehetnek egy `dict` formájában, amely egy vagy több megállót tartalmaz, vagy tetszőleges számú `stop_number=city` kulcsszópár.
A függvény ezután adja vissza az útválasztási `dict`-et frissítve egy további `key`-vel, amely az összes hozzáadott megállót sorrendben tartalmazó `list`-et tárolja.

```python
>>> add_missing_stops({"from": "New York", "to": "Miami"},
                      stop_1="Washington, DC", stop_2="Charlotte", stop_3="Atlanta",
                      stop_4="Jacksonville", stop_5="Orlando")

{"from": "New York", "to": "Miami", "stops": ["Washington, DC", "Charlotte", "Atlanta", "Jacksonville", "Orlando"]}
```

## 4. Bővítsd az útvonalinformációkat

Linus az útvonalprogramon dolgozott, és észrevette, hogy bizonyos útvonalakból hiányoznak fontos részletek.
A kezdeti útvonalinformáció `dict`-ként épült fel, és a barátod szeretné, ha frissítenéd azt a `dict`-et mindazzal, ami hiányozhat.
A rendszerben minden útvonal kissé eltérő részleteket igényel, ezért Linus igazán egy általános megoldást szeretne.

Készíts egy `extend_route_information()` nevű függvényt, amely két `dicts`-et fogad.
Az első `dict` az indulási és célvárosokat tartalmazza, amelyek között a vonat közlekedik.

A második `dict` egyéb útvonalrészleteket tartalmaz, például a vonat sebességét, hosszát vagy a hőmérsékletet.
A függvénynek egy összesített `dict`-et kell visszaadnia az összes útvonalinformációval.

~~~~exercism/note
A második `dict` tartalmazhat a példában láthatóktól eltérő vagy további tulajdonságokat is.
~~~~

```python
>>> extend_route_information({"from": "Berlin", "to": "Hamburg"}, {"length": "100", "speed": "50"})
{"from": "Berlin", "to": "Hamburg", "length": "100", "speed": "50"}
```

## 5. Javítsd a vagondepót

Amikor Linus a vagondepót felmérte, észrevette, hogy a vagonok nem a megfelelő sorrendben tárolódnak.
Az azonosító mellett minden vagonnak van egy színe, amely megfelel a szállított rakomány típusának.
A vagonokat a depóban rácsokban tárolják, ahol a rács minden oszlopában azonos színű vagonok vannak.

A logisztikai rendszer azonban úgy mutatja a depóban tárolandó vagonok `lists`-jeit, hogy a _soraik_ szín szerint vannak csoportosítva.
De ahhoz, hogy a tárolórács megfelelően működjön, minden _sorban_ három különböző színnek kell lennie, hogy az _oszlopok_ szín szerint igazodjanak.
A barátod szeretné, ha rendbe raknád a vagondepó `lists`-jeit, hogy a vagonok megfelelően tárolódjanak.

Készíts egy `fix_wagon_depot()` nevű függvényt, amely egy három elemből álló `list`-et fogad.
Minden `list` elem egy allista (vagy „sor”), amely három `tuples`-et tartalmaz.
Minden `tuple` egy `(<wagon ID>, <wagon color>)` pár.

A függvényednek vissza kell adnia egy `list`-et, amelyben a három „sor” `lists` úgy van átrendezve, hogy a vagonok a helyes pozíciókba kerüljenek.

```python
>>> fix_wagon_depot([
                    [(2, "red"), (4, "red"), (8, "red")],
                    [(5, "blue"), (9, "blue"), (13,"blue")],
                    [(3, "orange"), (7, "orange"), (11, "orange")],
                    ])

[
[(2, "red"), (5, "blue"), (3, "orange")],
[(4, "red"), (9, "blue"), (7, "orange")],
[(8, "red"), (13,"blue"), (11, "orange")]
]
```
