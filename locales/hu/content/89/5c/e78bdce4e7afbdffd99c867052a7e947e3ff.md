# Bevezetés

## Asszociatív tömbök

Az asszociatív tömbök indexként stringeket használnak, nem számokat.
Minden érvényes az asszociatív tömbökre, amit a [Tömbök][arrays] fogalom leír, csak néhány apró eltéréssel.
Általában a „kulcs” kifejezést használjuk, nem az „indexet”: az asszociatív tömbök kulcsokat rendelnek értékekhez.

### Asszociatív tömb deklarálása

A tömbökkel ellentétben az asszociatív tömböket **deklarálni kell**.
A `-A` opciót a `declare` parancshoz használd (vagy egy függvényben a `local` parancshoz):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Asszociatív tömb inicializálása

A kulcs-érték párokat a zárójelek közötti listában adjuk meg:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Ez a következőt írja ki:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Vedd figyelembe, hogy az asszociatív tömbök **rendezetlenek**.
~~~~

A deklaráció és az inicializálás egyetlen sorban is elvégezhető.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

Az újabb Bash-verziókban az inicializálás `(key value key value ...)` listát is használhat.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Ez a `(key value ...)` szintaxis külön szavakat követel az összetett értékadásban, ezért egy másik tömb közvetlen kiterjesztése **nem** úgy működik, ahogy várnád a Bash 5.3-as és újabb verzióiban:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Ahelyett, hogy a `"${kv[@]}"` kifejezést váltakozó kulcsokra és értékekre bontaná, a Bash a teljes kiterjesztést egyetlen kulcsként kezeli üres értékkel (és `bad array subscript` hibát ad, ha a `kv` üres).
Ha indexelt tömbből szeretnél feltölteni egy asszociatív tömböt, kettesével haladj végig az indexein, és minden párt külön rendelj hozzá.
~~~~

### Értékek elérése

Az elemek eléréséhez ugyanazt a szintaxist használod, mint a numerikusan indexelt tömböknél: `${mymap[$key]}`.

Az asszociatív tömbök kulcsai nem aritmetikai környezetben értékelődnek ki.
A szokásos paraméterkiterjesztési szintaxisra (a `$` jelre) van szükség.

### Kulcs létezésének ellenőrzése

Használd a `-v` tesztet, hasonlóan a [numerikusan indexelt tömbökhöz][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

Ez megkülönbözteti a hiányzó kulcsot attól a kulcstól, amelynek üres string az értéke.

### Értékadás asszociatív tömbnek

Az értékadás ugyanazt a szintaxist használja, mint a numerikusan indexelt tömböknél:

```bash
mymap[$key]="$value"
```

### Kulcs eltávolítása

Használd az `unset` parancsot, ahogy a [Tömbök][arrays] fogalomban is láttad.

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
A szimpla idézőjelek megakadályozzák, hogy a _shell_ kiterjessze a `$key` részt, így az `unset` a `mymap[$key]` szó szerinti szöveget kapja meg.
Ezután maga az `unset` parancs terjeszti ki a `$key` részt, amikor kideríti, melyik elemet kell eltávolítani.
Ez azt is biztosítja, hogy a szóközt vagy glob karaktereket tartalmazó kulcs érintetlen maradjon.
~~~~

### Kulcsok megszámlálása

A kulcs-érték párok számát ugyanaz a szintaxis adja meg, mint egy tömb hosszát:

```bash
echo "${#mymap[@]}"
```

### Iterálás

Egy `for value in "${mymap[@]}"` ciklussal iterálhatsz.
Általában viszont a kulcsot is szeretnéd megkapni az érték mellett.

Használd a `"${!mymap[@]}"` szintaxist, amelyet a [Tömbök][arrays] fogalomban is láttál.

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Ez a következőt írja ki:

```
second -> bar
first -> foo
third -> baz
```

Ne feledd, a kulcsoknak nincs sorrendje.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
