# Kiegészítés az utasításokhoz

## SNOBOL4-specifikus tudnivalók

A `binary-search.sno` fájlban lévő kódod minden tesztnél egyszer fut le.
A futtatás előtt a teszt beállítja ezeket a változókat:

- `INPUT.ARRAY`, a rendezett lista, pontosvesszővel (`;`) elválasztott egész számokból álló string, például `1;3;4;6;8;9;11`
- `INPUT.VALUE`, a keresendő érték, egy egész szám

Az üres listát a null string jelöli.

A `RESULT`-ba tedd be az érték listabeli helyét számként.
Az első elem a 0. helyen található.

Ha a bemenet érvénytelen, akkor a `RESULT`-ba ehelyett ezt a hibaüzenetet írd:

- `value not in array`
