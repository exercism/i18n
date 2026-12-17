# Utasítások

Hirtelen megkívánsz egy palacsintát.
Modern, technikailag jártas emberként úgy döntesz, hogy írsz egy bash-szkriptet, amely kiírja a bevásárlólistádat.

A teljes bevásárlólistát egy fájl tartalmazza.
A fájlnevet első parancssori argumentumként add át a szkriptnek.
A kiinduló kód ezt az argumentumot a `shopping_list_file` változóba menti neked; a változókra később térünk ki.
Minden részfeladat ugyanabba a szkriptbe épül be, ezért tartsd meg az előző részfeladatok kimenetét.
A kért kimeneten kívül ne írj ki semmit.

Futtasd a szkriptet így:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Írd ki a bevásárlólista nevét

A `head`, az `awk` vagy a `sed` (vagy bármely más, általad ismert eszköz) segítségével csak a `"$shopping_list_file"` első sorát írd ki.
A nevet a fájlból olvasd ki, ne pedig egy beégetett nevet írj ki az `echo` segítségével.
Ehhez a feladathoz nem kell mélyrehatóan megtanulnod ezeket az eszközöket; a tippekben megfelelő parancsokat találsz.

A megadott fájllal a kimenet ez legyen:

```text
Ingredients for pancakes
```

## 2. Számold meg a hozzávalókat

Mielőtt elindulsz, kíváncsi vagy, hány tétel szerepel ezen a bevásárlólistán.
Nem kell pontosan megszámolnod a hozzávalókat; a fájl sorainak száma elég jó közelítés.

A `wc` segítségével számold meg a `"$shopping_list_file"` sorait.
A bevásárlólista neve után, a sorok száma előtt írj ki egy üres sort.

A megadott fájllal ez a részfeladat a következő kimenetet adja hozzá az üres sor után:

```text
21 shopping-list.txt
```

## 3. Írd ki az író helyettesítését

Megérkezel a boltba, és kiderül, hogy elfogyott az író.
Szerencsére a helyettesítésekről szóló rész szerint sima tejet is használhatsz.

A sorok száma után írj ki egy üres sort.
Ezután az `echo` segítségével írd ki a következő mondatot:

```text
The substitution for buttermilk is    regular milk
```

Az `is` és a `regular milk` közötti négy szóköz szándékos.
A kimenetednek pontosan egyeznie kell ezzel.
