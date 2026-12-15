# Tippek

## Általános

- Minden részfeladat egy értéket hasonlít össze egy rögzített listával, és erre való a `case`.
- Minden `case`-hez kell egy `else`, még akkor is, ha a fölötte lévő ágak teljesnek tűnnek.
  Ha nincs ilyen, a program leáll, amikor egy érték semmire sem illeszkedik.

## 1. A zóna viteldíja

- Három `when` ág és egy `else`.
  Az `else` minden olyan számot lefed, amely nem zóna.
- A 0. zóna és egy ismeretlen zóna is ingyenes, de külön esetekről van szó; ha külön ágként írod le őket, azzal kifejezed, mit szeretnél.

## 2. Milyen típusú a jegy?

- Két betű ugyanazt az eredményt adja, ezért közös ágba kerülnek, és vesszővel elválasztva sorolod fel őket.
- Aposztrófok: az argumentum `CHAR`, nem `STR`.

## 3. Milyen típusú a nap?

- Két ág: az egyik két napot, a másik ötöt sorol fel.
- A stringek ugyanúgy összehasonlíthatók a `=` jellel, mint a számok, ezért változtatás nélkül működnek a `case`-ben.

## 4. A napi felső határ

- Már van egy rutinod, amely egy napból meghatározza a nap típusát.
  Hívd meg, majd a válasz alapján egy `case` szerkezettel ágazd el.
- Így a napok listáját csak egyszer kell leírni.
  Ha itt megismétled, az éppen az a hiba, amelyet ez a részfeladat tetten akar érni.
