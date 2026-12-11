# Utasítások

Nemrég új versklub nyílt a városban, és épp azon gondolkodsz, hogy benézz oda.
Mivel korábban már voltak kellemetlen esetek, a klub nagyon sajátos bebocsátási szabályokat vezetett be, amelyeket még a belépés megkísérlése előtt el kell sajátítanod.

A versklubnak két ajtaja van, egy elöl és egy hátul, és mindkettőt őr vigyázza.
A bejutáshoz ki kell találnod az aznapi jelszót.

A jelszó mindig egy versen alapul, és két lépésben fejthető meg:

1. Az őr felmondja a verset, soronként egyet, neked pedig a sor megfelelő betűjével kell válaszolnod.
2. Ezután az őr egyszerre megmondja az összes betűt, amivel válaszoltál, neked pedig le kell írnod őket egy papírra egy meghatározott formátumban.

A folyamat részletei attól függnek, melyik ajtón próbálsz bejutni.

## 1. Kérd le a mondat első betűjét

Az első ajtó jelszavához tartozó betűk meghatározásához a vers minden sorának első betűjével kell válaszolnod, amit az őr felmond.

Hogy szép jelszó jöjjön ki, a versklub tagjai szívesen használnak **akrosztichonos** verseket.
Ez azt jelenti, hogy a mondatok első betűi együtt egy szót adnak ki.
Íme egy példa egyik kedvenc szerzőjüktől, Michael Lockwood-tól:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Amikor az őr a `Stands so high` sort mondja fel, a válaszod `S`.
Amikor a `Huge hooves too` következik, a válaszod `H`.

Definiáld a `frontDoorResponse` eljárást, amely argumentumként a vers egy sorát kapja, és a sor első karakterét adja vissza.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Írd a szót nagy kezdőbetűvel

Most, hogy megvan az összes helyes betű, az első ajtó jelszavához már csak annyit kell tenned, hogy helyesen, nagy kezdőbetűvel írod a szót.

Definiáld a `frontDoorPassword` eljárást, amely egy stringet fogad (az 1. részfeladatban összegyűjtött betűket), és helyesen, nagy kezdőbetűvel adja vissza: az első karakter nagybetű, a többi karakter pedig kisbetű.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Kérd le a mondat utolsó betűjét

A hátsó ajtó jelszavához tartozó betűk meghatározásához a vers minden sorának utolsó betűjével kell válaszolnod, amit az őr felmond.

A versklub tagjai igazán leleményesek.
A korábban említett vers egyben **telestichon** is, ami azt jelenti, hogy a mondatok utolsó betűi is egy szót adnak ki:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Amikor az őr a `Stands so high` sort mondja fel, a válaszod `h`.
Amikor a `Huge hooves too` következik, a válaszod `o`.

Figyeld meg, hogy az őr néha stiláris szüneteket tart (szóközök formájában) a sor elején vagy a végén.
Ezeket a szüneteket figyelmen kívül kell hagynod, hogy a helyes betűt kapd meg.

Definiáld a `backDoorResponse` eljárást, amely argumentumként a vers egy sorát kapja, és a sor utolsó, nem szóköznek számító karakterét adja vissza.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Légy udvarias

A versklubba a hátsó ajtón át csak akkor juthatsz be, ha különösen udvarias vagy.
A jelszó megfejtéséhez ezúttal tehát helyesen, nagy kezdőbetűvel kell írnod a szót, és a végére kell biggyesztened a `", please"` szöveget.

Definiáld a `backDoorPassword` eljárást, amely egy stringet fogad (a 3. részfeladatban összegyűjtött betűket), és a nagy kezdőbetűs jelszó udvarias változatát adja vissza.

```tcl
backDoorPassword "horse"
# => Horse, please
```
