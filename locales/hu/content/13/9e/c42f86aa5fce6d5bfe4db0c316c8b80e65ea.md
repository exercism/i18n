# Saját iterátorok

Iterátorokat már a `bird-survey` óta használsz.
Most te írsz egyet.

## yield

Az iterátor olyan, mint egy rutin, két különbséggel: a neve egy `!` jellel végződik, és a `return` helyett `yield`-del ad át értékeket.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

A `yield` átad egy értéket az iterátort hívó ciklusnak, majd **várakozik**.
Amikor az a ciklus újra sorra kerül, az iterátor közvetlenül a `yield` után folytatja, és minden pontosan úgy marad, ahogy otthagyta: a változói, a saját ciklusa és a helye.

Ez az iterátor lényege: egy rutin, amely félúton meg tud állni, és onnan folytatható.
Egy óránként duplázódó tészta mérete 50, aztán 100, aztán 200, a `size` pedig emlékszik, hol tartott:

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

A `rising!` magától soha nem ér véget; az itteni ciklus akkor áll meg, amikor a `times!` befejeződik.

## Befejezés

Az iterátor kétféleképpen érhet véget.

**Kifogyás.**
Amikor az iterátor saját ciklusa befejeződik, vagy a rutin eléri a végét, az iterátor véget ér, és a hívó ciklus azonnal befejeződik.

**quit.**
A `quit` azonnal véget vet neki, érték átadása nélkül.

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

Ez addig adja át a sütőbe kerülő tálcák méretét, amíg a következő már nem férne be, akkor pedig megáll.
Ha előbb elfogynak a tálcák, az is véget vet neki.
A `quit` szerepe az iterátornál ugyanaz, mint a `return` szerepe a rutinnál, azzal a különbséggel, hogy ez nem ad át értéket: nincs már mit átadni.

## once

Az `once` jelöléssel ellátott argumentum csak egyszer, a ciklus indulásakor értékelődik ki, nem minden egyes körben:

```sather
   rising!(once start : INT) : INT is
```

Használd mindenre, ami nem változik a körök között, vagyis a legtöbb argumentumra.
A könyvtár saját iterátorai is ezt teszik: `upto!(once i : SAME)`.

## Érték nélküli iterátorok

Egy iterátornak nem kell semmit átadnia.
A `times!` ilyen, és a saját iterátorod is lehet ilyen:

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

A `yield` önmagában nem ad át semmit, csak hagyja, hogy a ciklus tovább fusson.

## Hol tárolódik a pozíció

Minden *programbeli hely*, amely iterátort hív, saját pozíciót tart számon.
Ezért ha ugyanazt az iterátort kétszer hívod meg egy ciklustörzsben, kétszer is végigfut.
Most már láthatod, miért: a két hívás két külön megállított rutin.
