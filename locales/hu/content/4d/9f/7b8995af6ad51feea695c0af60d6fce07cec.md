# Tippek

## Általános

- Minden feladathoz a `string match ?-nocase? pattern string` parancsot használd.
- A literál glob mintákat mindig tedd kapcsos zárójelbe `{...}`, hogy a Tcl ne értelmezze a `[...]` vagy `\` jeleket, mielőtt a `string match` lefut.
- A teljes `string match` és glob szintaxis részleteiért lásd a [Tcl `string` kézikönyvoldalát][tcl-string].

## 1. Egy útvonal egyeztetése glob mintával

- Add át a `$pattern` és a `$path` értékét közvetlenül a `string match` parancsnak.

## 2. Egy útvonal egyeztetése kis- és nagybetű megkülönböztetése nélkül

- A `string match` parancsban a `-nocase` kapcsolót a `$pattern` és a `$path` elé tedd.

## 3. Verziózott API-útvonal ellenőrzése

- Kombináld a literál `/api/v` előtagot, az egyjegyű karaktereket jelölő `[0-9]` karakterosztályt, egy literál `/` jelet, valamint a `*`-ot bármilyen további útvonalra.

## 4. Helyettesítő karakteres útvonal felismerése

- A literál csillagot `\*` formában escape-eld, és mindkét oldalán `*` helyettesítő karakterekkel vedd körül, hogy a `$route` bármely pontján illeszkedjen.

## 5. Szögletes zárójeles címke ellenőrzése

- A nyitó és a csukó szögletes zárójelet `\[` és `\]` formában escape-eld.
- A zárójelek közé tedd a `?` (egy karakter) és a `*` (nulla vagy több karakter) jelet, hogy legalább egy karakter legyen köztük.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
