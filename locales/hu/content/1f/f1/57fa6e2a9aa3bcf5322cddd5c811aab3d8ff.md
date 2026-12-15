# Tippek

## Általános

- Az itteni rutinok mindegyike törttel tér vissza, ezért mindegyik `: FLTD` típusú.
- Az aritmetikában a konstansoknak ugyanolyan típusúnak kell lenniük: az `FLTD`-ként írt egész számhoz is kell a `.0d`.

## 1. Egy oktávval feljebb

- A frekvencia kétszerese egy szorzás, `FLTD` konstanssal.

## 2. Egy oktávval lejjebb

- A fele osztás.
  Az egész számokkal ellentétben az `FLTD`-n a `/` megőrzi a felet.

## 3. Félúton

- Add össze őket, és felezd meg.
  A zárójel számít: a `/` előbb fut le, mint a `+`, így zárójel nélkül az összeg helyett csak a második frekvenciát felezed meg.

## 4. Mekkora az eltérés?

- Vond ki az egyiket a másikból, majd `.abs`, hogy eltűnjön a mínuszjel.
- Megint a zárójel: a `.abs`-nak a teljes kivonásra kell vonatkoznia, nem csak a második számra.

## 5. A gyakorlás felosztása

- A két argumentum `INT`, a válasz viszont `FLTD`, így valaminek át kell alakítania.
- Mindkettőt alakítsd át `.fltd`-vel **mielőtt** osztasz.
  Ha előbb osztasz, elveszik a tört, és az utólagos átalakítás már nem hozza vissza.
