# Tesztek

Minden feladathoz tartozik egy tesztprogram, a `test.sno`. Beolvassa a megoldásfájlodat, lefordítja a `CODE` használatával, majd minden tesztesetre egyszer lefuttatja.

Minden futtatás előtt a tesztprogram beállítja azokat a változókat, amelyeket a megoldásod olvas: azokat, amelyeknek a neve `INPUT.`-tal kezdődik (ilyen például az `INPUT.YEAR`), valamint a `PROPERTY` változót, amely a vizsgált tulajdonság nevét tartalmazza. A megoldásod a `RESULT` változóban hagyja az eredményt. Az egyes feladatok vázában láthatod, milyen bemeneti változókat használ.

## A tesztek futtatása

A feladat mappájából futtasd:

```shell
snobol4 test.sno
```

A program tesztenként egy sort ír ki, amely `... OK` vagy `... FAIL` végződésű, majd egy összegzést, például ezt: `9 tests. 9 passes, 0 failures.`. A kilépési állapota a sikertelen tesztek száma.

Ha csak bizonyos teszteket szeretnél futtatni, add meg a sorszámukat:

```shell
snobol4 test.sno 2 5 7
```

A tesztek és a sorszámuk listázásához:

```shell
snobol4 test.sno -list
```

## A megoldás futtatása önmagában

Az egyes vázak első sora a billentyűzetről olvassa be a bemenetet, amikor a megoldást önmagában futtatod:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

A tesztprogram beállítja a `DESCRIPTION` változót, ezért a tesztek alatt az `IDENT` meghiúsul, és ez a sor semmit sem tesz. Ha látni szeretnéd az eredményt, amikor lefuttatod a `snobol4 leap.sno` parancsot és beírsz egy évet, akkor közvetlenül az `END` sor elé illeszd be az `OUTPUT = RESULT` sort.

## A megoldás megírása

- A teljes megoldásod a megoldásfájl `END` sora fölött legyen.
- Ne ugorj az `END`-re a megoldásodból. Hagyd, hogy az utolsó utasításánál fusson ki, vagy ugorj egy saját címkére, amelyet közvetlenül az `END` elé helyeztél.
- A megjegyzéssorok, amelyek `*`-tal kezdődnek, és a folytatósorok, amelyek `+`-tal vagy `.`-tal kezdődnek, ugyanúgy működnek, mint bármely SNOBOL4-programban.
- A változók megtartják az értéküket az egyik teszttől a másikig, ezért minden változót állíts be, mielőtt használod.
