# Tippek

## Általános

- Olvass a [csővezetékekről][pipelines] és a [parancslistákról][lists] a bash kézikönyvében.
- A csővezeték minden parancsa az előtte álló parancs kimenetét olvassa.
- A `grep`, `cut`, `sort`, `uniq`, `head` és `tail` parancsok mindegyike egy apró feladatot lát el.
  Olvasd el a man oldalaikat, hogy megtaláld a szükséges opciókat.
- Próbáld ki az egyes csővezetékeket parancsonként.
  A következő parancsot csak akkor add hozzá, ha az eddigi kimenet jónak tűnik.

## 1. A hibák forrásainak listázása

- Csak azokat a sorokat tartsd meg, amelyekben a szint `ERROR`.
- A `cut` paranccsal jelölj ki egy mezőt, és mondd meg neki, melyik karakter választja el a mezőket.
- A `sort` parancsnak van egy opciója az ismétlődő sorok eltávolítására.

## 2. A leggyakoribb szint megkeresése

- Kezdd azzal, hogy kijelölöd az egyes bejegyzések szintjét.
- A `uniq` csak az egymás mellett álló sorokat hasonlítja össze, ezért előbb rendezd a sorokat.
- A `uniq` ki tudja írni az általa összevont sorok darabszámát.
  Ezzel a szám minden sor elé kerül, néhány szóköz után.
- Rendezd újra a megszámolt sorokat, ezúttal szám szerint, hogy a legnagyobb darabszám kerüljön az első helyre.
- A `head` a bemenete elejéről vesz sorokat.
- Távolítsd el a darabszámot a kimenetből.
  A `tr` össze tud vonni egymást követő szóközöket eggyé, utána a `cut` kijelölhet egy mezőt.

## 3. A legutóbbi hibák megjelenítése

- Kezdd ugyanazzal a `grep` paranccsal, mint az első részfeladatban.
- A `tail` a bemenete végéről vesz sorokat, és az opciója a kivenni kívánt sorok számát várja.
- A forrás és az üzenet kiírásához a `cut` mezők tartományát is ki tudja jelölni: egy szám és utána egy kötőjel azt a mezőt és az utána következő összes mezőt jelöli ki.

## 4. Riaszd a riasztást

- A `grep` parancsnak van egy opciója, amitől semmit sem ír ki.
  A kilépési állapotából megtudhatod, talált-e valamit.
- Az `&&` operátor csak akkor futtatja a következő parancsot, ha az előző sikeresen lefutott.
- Egy parancslista kilépési állapota az utolsó lefutott parancs kilépési állapota.
  Ha a `grep` nem talál semmit, a kilépési állapota nem nulla.

## 5. A naplófájl ellenőrzése

- Használd ugyanazt a csendes `grep` parancsot, mint az előző részfeladatban, egy olyan opcióval, amellyel egyetlen minta illeszkedhet bármelyik szóra.
- A `||` operátor csak akkor futtatja a következő parancsot, ha az előző nem sikerült.
- Az `exit` parancs leállítja a szkriptet.
  Van egy opcionális argumentuma, amely beállítja a kilépési állapotát, ha pedig nincs, az előző kilépési állapotot veszi át.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
