# Tippek

## Általános

- Egy módosíthatatlan osztályban nincs `new`.
  A `create` egy már létező, `SAME` típusú változóval indul, ahogy a bevezetőben szereplő `create` is.
- Az értéket felvevő attribútumrutin nem változtatja meg azt a változót, amelyen meghívják.
  Egy új irányt ad vissza, és épp ezért ezt kell visszaadni.

## 1. Vegyél fel irányt

- A `%` a tartományba hozza a számot, de a `-10 % 360` csak azért `350`, mert a Sather `%` operátora pozitív jobb oldal esetén soha nem ad negatív eredményt.
  Így egyetlen `%` önmagában elég, nem kell külön eset a negatív számokra.
- Az utófeltétel a visszatérési típus és az `is` közé kerül, a `result` pedig az az irány, amelyet vissza kell adni.
  A fokai ugyanúgy olvashatók ki belőle, mint bármelyik attribútum.

## 2. Fordulj

- Add hozzá az elfordulást a fokokhoz, és a kapott összegből hozz létre új irányt a `#` operátorral.
- A `create` már visszahozza az eredményt a tartományba, így azon sem kell külön intézkedned, ha az elfordulás átlépi az északi irányt.

## 3. Hasonlítsd össze

- Egyetlen sor: hasonlítsd össze a két `degrees` attribútumot.
- Az argumentum típusa `SAME`, az attribútumát pedig a szokásos módon, ponttal olvasod ki.

## 4. Nevezd el a pontot

- A trükk az, hogy egy fél szegmensnyit eltolsz, mielőtt elosztanád a szegmens méretével, így mindig az adott pont *középpontjától* mérünk.
  Ezután a pontok számával vett `%` a tartomány tetejét visszahajtja a „north” értékre, így a „north” kapja a 0-t, a „north-east” az 1-et, és így tovább.
- Ezután egy `case` következik erre a számra a nyolc névvel, és egy `else` is, amire a `case`-nek mindig szüksége van, még akkor is, ha a nyolc ág minden lehetséges értéket lefed.

## 5. Írd le

- A `+` összefűzi a darabokat, de csak a stringhez lehet hozzáadni valamit.
  Itt a szám áll elöl, ezért `.str` kell rá, hogy elinduljon az összefűzés.
  A `"a" + 1` rendben van, a `1 + "a"` viszont nem fordul le.
- Hívd meg a `point`-ot ahelyett, hogy újra kiszámolnád a nevet.
