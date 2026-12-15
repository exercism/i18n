# Utasítások

Te kezeled a kelléktáblát az iskolai színdarabhoz.
A kellékek egy leképezést alkotnak: a kellék nevétől ahhoz, hogy hány darab van belőle.

Mielőtt felmegy a függöny, a szereplők odajönnek megkérdezni, hogy elvehető-e egy kellék.
Megnézed a táblát, és megmondod nekik; még nem adsz át semmit.
Egyik részfeladat sem módosítja a leképezést.

Mindhárom részfeladat a `MISSING_PROPS` osztályba kerül.

## 1. Mennyi van belőle?

Add vissza, hogy hány darab van egy kellékből.
Ha a kellék egyáltalán nincs a táblában, dobj egy kivételt, amelynek szövege a `"Unknown prop: "`, utána pedig a kellék neve következik.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Figyelj a különbségre aközött, hogy valamiből nulla darab van, és hogy egyáltalán nincs ilyen kellék.
Az a kellék, amely nulla darabszámmal szerepel a táblában, ismert; egyszerűen elfogyott.

## 2. Elvehető egy darab?

Add vissza, hogy hány darab maradna, ha elvennének egyet.
Ne módosítsd a leképezést: ez csak egy ellenőrzés.
Ha a kellék szerepel a táblában, de már nincs belőle egy sem, dobj egy kivételt, amelynek szövege a `"Out of "`, utána pedig a kellék neve következik.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Egy olyan kellék, amely egyáltalán nincs a táblában, továbbra is `"Unknown prop: ..."` kivételt dobjon, és ezt az üzenetet ne kelljen kétszer megírnod.

## 3. Jelents vissza

Bármi is történik, üzenetet adj vissza, ne kivételt dobj.
Ez az a válasz, amelyet felolvasol a szereplőnek, és a 2. részfeladathoz hasonlóan nem módosítja a leképezést.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Ha egy darab elvehető, az üzenet így áll össze: `"Took "`, a név, `", "`, hogy hány darab maradna, és `" left"`.
Ha nem, az üzenet pontosan ugyanaz, mint amit kivételként dobnál.
