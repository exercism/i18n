# Iteratori

Percorrere un array con un contatore richiede quattro righe di operazioni preliminari prima di poter fare qualsiasi cosa:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

Il contatore, il test di fine e l'incremento non hanno nulla a che vedere con la semina. Un **iteratore** fa tutte e tre le cose.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` consegna un elemento a ogni giro e termina il ciclo quando non ce ne sono più. Niente contatore e nessun modo di andare oltre la fine dell'array.

## Chiedi prima all'iteratore

Quando un iteratore si esaurisce, il ciclo termina proprio lì, a metà della riga che lo ha chiamato. Tutto ciò che quella riga aveva già fatto resta fatto. Sather procede lungo una riga da sinistra a destra, quindi in

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "` è già stato stampato quando `elt!` non trova più nulla, e l'output termina con un `Sow ` di troppo. Prendi il valore in una variabile su una riga a sé, come sopra, e poi usalo. Quando quella riga termina il ciclo, non è ancora successo nulla.

## Il punto esclamativo

Il `!` contrassegna un iteratore. Ne hai già incontrati tre, `until!`, `while!` e `break!`, e seguono tutti la stessa regola: **un iteratore si può chiamare solo all'interno di un ciclo.** Scrivere `crops.elt!` fuori da un ciclo è un errore.

Un iteratore chiamato all'interno di un ciclo viene interrogato per un valore a ogni giro. Quando non ne ha più, il ciclo termina immediatamente, in qualunque punto del corpo si trovi la chiamata.

## Quattro per iniziare

`elt!` fornisce gli elementi di un array o di una stringa, in ordine.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Gli elementi di una stringa sono i suoi caratteri, quindi su una stringa `elt!` fornisce un `CHAR` a ogni giro:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` conta. `1.upto!(3)` fornisce 1, 2, 3 e poi termina il ciclo.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Quando conta solo il numero di giri, `times!` è più semplice. `3.times!` esegue il ciclo tre volte e non fornisce proprio nulla, quindi non c'è nessuna variabile da nominare: è un'istruzione a sé.

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` termina il ciclo subito, quindi il corpo non viene eseguito affatto.

Contare da `0` a `.size - 1` fornisce le posizioni di un array, per quando conta anche la posizione e non solo il valore:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` conta nell'altro verso. `3.downto!(1)` fornisce 3, 2, 1. Contare all'indietro da `.size - 1` a `0` visita le posizioni dall'ultima alla prima, ed è il modo rapido per trovare l'*ultimo* di qualcosa: fermati al primo che incontri andando all'indietro.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Le parentesi contano. Senza di esse, `crops.size - 1.downto!(0)` conta all'indietro da `1`, non dall'ultima posizione, perché la chiamata avviene prima della sottrazione.

`stepto!` conta a passi di qualsiasi dimensione. `1.stepto!(9, 2)` fornisce 1, 3, 5, 7, 9: da `1` a `9`, due alla volta. Si ferma prima di superare la fine, quindi `1.stepto!(10, 4)` fornisce 1, 5, 9. Un passo negativo conta all'indietro: `10.stepto!(0, -5)` fornisce 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

Tutti e quattro sono routine ordinarie che per caso terminano con `!`, quindi si chiamano con un punto, su un array o su un numero.

## Conservare il risultato

Il ciclo termina da solo, quindi tutto ciò che viene calcolato al suo interno va conservato in una variabile dichiarata **all'esterno**: altrimenti sparisce quando termina il ciclo.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Dividere una stringa

`(s + c).split!(c)` fornisce i pezzi della stringa `s` separati dal carattere `c`, con ogni pezzo che termina con `c`:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Togli l'ultimo carattere di ogni pezzo per ottenere le parole da sole:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
