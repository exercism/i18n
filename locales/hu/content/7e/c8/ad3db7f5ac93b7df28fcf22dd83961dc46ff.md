# Bevezetés

## Paraméterkiterjesztés

_A paraméterkiterjesztés_ az, ami akkor történik, amikor a bash lecseréli a `$name` részt egy értékre.
Kapcsos zárójelekkel írva, `${name...}`, az értéket útközben is módosíthatja.

Képzeld el, hogy van egy változód, amelyben egy fájlnév szerepel, például `/home/alice/report.txt`, és csak az alapnevet szeretnéd, a `report.txt`-t.
Vagy talán a `.txt`-t szeretnéd `.bak`-ra cserélni, hogy biztonsági mentést készíts.
Lehet, hogy alapértéket szeretnél használni, ha a szkriptnek nincs argumentuma.
Lehet, hogy egy másik programhoz nyúlnál a string módosításához, de a bash mindezt maga is el tudja végezni a paraméterkiterjesztés részeként.

Néhány ezek közül ismerős lehet a [Változók][variables] szakaszból.

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

A legtöbb paraméterkiterjesztés magát a változót érintetlenül hagyja.
Csak azt befolyásolják, amit a kiterjesztés előállít.
Az eredmény megtartásához rendeld hozzá egy változóhoz.

A legtöbb ilyen forma pozíciós paramétereken is működik, például `${1%.txt}`.

### Hossz

`${#name}` az értékben lévő karakterek száma.
Ez különbözik a `$#`-tól, amely az argumentumok száma.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
Mi számít karakternek, az a _locale_ beállításaidtól függ, vagyis a rendszered nyelvi beállításaitól.
UTF-8 locale esetén az `é` egy karakter.
A `C` locale-ban a bash bájtokat számol, és az `é` két bájtot foglal el.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Néhány olyan szimbólum, amely egy karakternek látszik, például egy zászló emoji, valójában több karakterből áll össze, és mindegyiket külön számolja.
A részstring-kiterjesztés ugyanígy számol.
~~~~

### Részstringek

`${name:offset:length}` `length` karaktert vesz el a `name`-ben tárolt értékből, az `offset` pozíciótól kezdve.
Az első karakter a 0. pozícióban van.
Hossz nélkül az érték végéig mindent megkapsz.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

A negatív offset az érték végétől számol.
Akár pozitív, akár negatív az offset, ha túlnyúlik az értéken, az eredmény üres lesz.
Tegyél egy szóközt a mínuszjel elé, mert a `:-` valami mást jelent, ahogy alább látni fogjuk.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Előtag vagy utótag eltávolítása

Ezek a kiterjesztések a minta egyező szövegét távolítják el az érték egyik végéről.
A minták azok a glob minták, amelyekkel a [Fájlnévkiterjesztés][glob] részben találkoztál, és amelyeket a [Feltételes utasítások][conditionals] részben használtál: `*`, `?` és `[...]`.
Itt az értékre illeszkednek, nem fájlnevekre.

| Kiterjesztés       | Eltávolítja                     |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | a legrövidebb egyezést az elején |
| `${name##pattern}` | a leghosszabb egyezést az elején  |
| `${name%pattern}`  | a legrövidebb egyezést a végén   |
| `${name%%pattern}` | a leghosszabb egyezést a végén    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Hogy megjegyezd, melyik melyik: egy amerikai billentyűzeten a `#` a `%` bal oldalán van, és a `#` az érték bal végén működik.
A duplázott szimbólum többet távolít el.

A mintának pontosan az érték elején (vagy pontosan a végén) kell illeszkednie.
Ha nem illeszkedik, nem távolít el semmit.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Ezekkel kiveheted a könyvtárat vagy a kiterjesztést egy útvonalból.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Ha az értékben nincs `/`, vagy nincs `.`, a minta nem illeszkedik, és az egész értéket visszakapod.

Gyakori felhasználás, hogy szétválasztasz egy értéket egy elválasztónál.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Az értékadás jobb oldalán nem kell idézőjel: a bash ott nem bontja szavakra az értéket.
Ha az értékben nincs `=`, nem távolít el semmit, és a `key` és a `value` is az egész stringet kapja.

### Keresés és csere

`${name/pattern/replacement}` lecseréli a minta első egyezését.
`${name//pattern/replacement}` minden egyezést lecserél.
A keresés és csere _mohó_: minden egyezés a lehető leghosszabb.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Csere nélkül az egyezések törlődnek.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Kezdd a mintát `#` jellel, hogy csak az érték elején illeszkedjen, vagy `%` jellel, hogy csak a végén.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Egy `/` illesztéséhez tegyél elé egy visszaperjelet.
A visszaperjel azt is eléri, hogy a `*` vagy a `?` szó szerint illeszkedjen.
Keresésnél és cserénél írj `\#` vagy `\%` jelet, hogy egy szó szerinti `#` vagy `%` karakterre illeszkedj a minta elején.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
A bash 5.2-es és újabb verzióiban a cserében szereplő `&` a talált szöveget jelöli, még akkor is, ha a teljes kiterjesztés kettős idézőjelben van.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Ha sima `&`-et szeretnél, tegyél elé visszaperjelet.
A megjegyzésben szereplő tanácsok és példák a bash 5.2-es és újabb verzióira vonatkoznak: a régebbi verziók megtarthatják a visszaperjelet vagy az idézőjeleket az eredményben.

Ez egy változóból származó `&`-re is igaz.
Idézd a változót, hogy az értékét úgy használd, ahogy van.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Idézőjelek és minták

Tedd kettős idézőjelbe a teljes kiterjesztést, ahogy egy sima változónál tennéd.
A benne lévő minta továbbra is mintaként működik.

Ha a minta egy változóból származik, a változó értékében lévő `*`, `?` és `[...]` helyettesítő karakterként működik.
Idézd a változót, hogy az értékére szó szerint illeszkedj.
Ebben a példában az idézőjel nélküli `***` bármilyen szövegre illeszkedik, így az egész sor eltávolítódik.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Alapértelmezett értékek

Ezek a kiterjesztések olyan változóval foglalkoznak, amelynek lehet, hogy nincs értéke.
Egy változó _beállítatlan_, ha soha nem kapott értéket, és _üres_, ha az értéke üres string, például `name=""`.

| Kiterjesztés       | Ha a `name` beállítatlan vagy üres                |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | `word` értékké bővül                              |
| `${name:=word}`    | `word` értéket rendel a `name` változóhoz, majd arra bővül |
| `${name:?message}` | `message` üzenetet hibaüzenetként kiírja, és leállítja a szkriptet |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

A `:=` nem tud értéket adni pozíciós paramétereknek, ezért azoknál a `:-`-t használd.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

A `:?` használatakor egy hiányzó értékkel futó szkript hibával leáll.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

Az üzenet előtti `1` a paraméter neve.
A szkript neve és a sorszám a szkriptedtől függ.

Van `${name:+word}` is, amely fordítva működik: csak akkor bővül `word` értékké, ha a `name`-nek van értéke.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Mindegyik felírható kettőspont nélkül is: `${name-word}`, `${name=word}`, `${name?message}` és `${name+word}`.
Ebben az esetben az üres érték is értéknek számít, és csak a beállítatlan változót tekintjük hiányzónak.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Kis- és nagybetű váltása

`^^` nagybetűssé alakít egy értéket, a `,,` pedig kisbetűssé.
Egyetlen `^` vagy `,` csak az első karaktert változtatja meg.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

A kis- és nagybetű váltásához a bash 4.0-s vagy újabb verziója kell.
A macOS-hez járó bash régebbi.

### Egyszerre csak egy kiterjesztés

Nem alkalmazhatsz egy ilyen formát egy másik eredményére: valami olyasmi, mint `${${path##*/}%.*}`, hiba.
Ha két dolgot akarsz tenni egy értékkel, használj két lépést.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

A bash kézikönyve ezeket és még többet a [Shell paraméterkiterjesztés][param-exp] részben ír le.

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
