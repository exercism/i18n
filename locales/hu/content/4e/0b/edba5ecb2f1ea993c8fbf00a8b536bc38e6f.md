# Iterátorok

Egy tömb bejárása számlálóval négy sor előkészületet igényel, mielőtt bármi érdemi munka elkezdődne:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

A számlálónak, a befejezési feltételnek és a léptetésnek semmi köze a magvetéshez. Egy **iterátor** mindhármat elvégzi.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

Az `elt!` minden körben átad egy elemet, és véget vet a ciklusnak, amikor már nincs több. Nincs számláló, és nincs mód arra sem, hogy túlfuss a tömb végén.

## Előbb kérdezd meg az iterátort

Amikor egy iterátor kifogy, a ciklus ott nyomban véget ér, annak a sornak a közepén, amelyik meghívta. Amit az a sor addig elvégzett, az már megtörtént, és úgy marad. A Sather egy sort balról jobbra dolgoz fel, ezért a következő kódban:

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

Mire az `elt!` úgy találja, hogy nincs több elem, a `"Sow "` rész már kiment a kimenetre, és a kimenet egy felesleges `Sow ` résszel végződik. Vedd át az értéket egy saját sorban egy változóba, ahogy fent láttad, és csak utána használd. Amikor az a sor véget vet a ciklusnak, még semmi sem történt.

## A felkiáltójel

A `!` iterátort jelöl. Hárommal már találkoztál (`until!`, `while!` és `break!`), és ugyanaz a szabály vonatkozik rájuk: **egy iterátort csak cikluson belül lehet meghívni.** `crops.elt!`-et cikluson kívül leírni hiba.

A cikluson belül meghívott iterátortól minden körben értéket kérünk. Amikor már nincs több értéke, a ciklus azonnal véget ér, bárhol is van a hívás a törzsben.

## Négy, amivel kezdheted

Az `elt!` egy tömb vagy egy string elemeit adja sorban.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Egy string elemei a karakterei, ezért egy stringen az `elt!` minden körben egy `CHAR`-t ad:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

Az `upto!` számol. Az `1.upto!(3)` 1-et, 2-t és 3-at ad, majd véget vet a ciklusnak.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Amikor csak a körök száma számít, a `times!` egyszerűbb. A `3.times!` háromszor futtatja a ciklust, és egyáltalán nem ad semmit, így nincs változó, aminek nevet kellene adni: önálló utasítás.

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

A `0.times!` azonnal véget vet a ciklusnak, így a törzs egyáltalán nem fut le.

A `0`-tól a `.size - 1`-ig számolva egy tömb pozícióit kapod, amikor nemcsak az érték, hanem a pozíció is számít:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

A `downto!` ellenkező irányban számol. A `3.downto!(1)` 3-at, 2-t és 1-et ad. Ha a `.size - 1`-től `0`-ig számolsz visszafelé, a pozíciókat a végétől az eleje felé járod be, ami gyors módja valami *utolsó* példányának megtalálására: állj meg az elsőnél, amelyet visszafelé haladva találsz.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

A zárójelek számítanak. Nélkülük a `crops.size - 1.downto!(0)` a `1`-től számol visszafelé, nem az utolsó pozíciótól, mert a hívás a kivonás előtt történik.

A `stepto!` bármekkora lépéssel számol. Az `1.stepto!(9, 2)` 1-et, 3-at, 5-öt, 7-et és 9-et ad: `1`-től `9`-ig, kettesével. Mielőtt átlépné a végét, megáll, ezért az `1.stepto!(10, 4)` 1-et, 5-öt és 9-et ad. A negatív lépés visszafelé számol: a `10.stepto!(0, -5)` 10-et, 5-öt és 0-t ad.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

Mind a négy egyszerű rutin, amely épp `!`-ra végződik, ezért mindegyiket ponttal hívod meg, tömbön vagy számon.

## Az eredmény megtartása

A ciklus magától véget ér, ezért amit benne kiszámolsz, azt egy **kívül** deklarált változóban kell megtartanod. Különben eltűnik, amikor a ciklus véget ér.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## String felbontása

A `(s + c).split!(c)` a `s` string darabjait adja a `c` karakterrel elválasztva, úgy, hogy minden darab `c`-vel végződik:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Hagyd el minden darab utolsó karakterét, hogy megkapd a szavakat önmagukban:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
