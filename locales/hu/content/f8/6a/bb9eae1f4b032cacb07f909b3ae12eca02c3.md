# Tippek

## Általános

- Töltsd be a modulokat a `List = require 'pl.List'`, `Set = require 'pl.Set'` és `tablex = require 'pl.tablex'` utasítással.
- Nézd át a [Penlight dokumentációját][penlight-docs].

## 1. Írd meg a főcímet

- A `List` egy listát készít, amelynek vannak `slice`, `map` és `join` metódusai.
- A `slice` az első és az utolsó pozíciót veszi át, és mindkettő benne van.
- A `map` használhat olyan függvényt, amely megkapja egy elem nevét.

## 2. Keresd meg a megfizethető elemeket

- A `filter` megtartja azokat az elemeket, amelyekre egy függvény igaz, a `map` pedig elkészíti a neveket.
- A `filter`-nek átadott függvény használhatja a saját függvényed `limit` értékét.

## 3. Add össze az árakat

- A `map` segítségével készíts egy árlistát, a `reduce`-szal pedig add össze őket.
- Nézd meg, mit ad a `reduce` egy üres listára.

## 4. Keresd meg a közös címkéket

- A `Set` egy listából halmazt készít.
- A halmazok egyik operátora azokat az értékeket adja, amelyek mindkettőben benne vannak.

## 5. Gyűjtsd össze az összes címkét

- Készíts halmazt minden elemhez, majd vond össze őket.
- A halmazok egyik operátora azokat az értékeket adja, amelyek az egyik vagy a másik halmazban benne vannak, a `reduce` pedig össze tudja vonni a halmazokat.
- Nézd meg, mit ad a `reduce` egy üres listára.

## 6. Ellenőrizd a kötelező címkéket

- Készíts halmazt a kívánt címkékből, és egy másikat az elem címkéiből.
- A halmazok egyik operátora megmondja, hogy az első halmaz minden értéke benne van-e a másodikban.
- Tedd zárójelbe a halmazokat, ahogy a `Set(wanted)` esetében, ha a hívást operátor követi.

## 7. Készíts pillanatképet

- A `tablex.copy` csak a legfelső szintet másolja, a benne lévő táblák továbbra is közösek maradnának.
- A `tablex`-nek van egy függvénye, amely a benne lévő táblákat is másolja.

## 8. Keresd meg a megváltozott mezőket

- Találj ki egy módot arra, hogyan kaphatod meg mindkét tábla mezőneveit, a hozzáadott és az eltávolított mezőkkel együtt.
- A `tablex.keys` egy tábla kulcsait `List`-ként adja vissza.
- A `tablex.deepcompare` két értéket a tartalmuk alapján hasonlít össze, a bennük lévő táblákkal együtt.
- A `List`-nek vannak `filter` és `sort` metódusai, és a `sort` visszaadja a listát.

## 9. Töltsd ki az alapértékeket

- A `tablex.merge` egy új táblát ad, és nem változtatja meg a két táblát.
- Gondold végig, melyik táblának kell utolsónak jönnie.
- Ha nem `true` az utolsó argumentum, a `tablex.merge` csak azokat a mezőket adja, amelyek mindkét táblában benne vannak.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
