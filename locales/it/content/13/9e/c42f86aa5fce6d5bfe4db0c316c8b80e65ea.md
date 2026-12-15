# Iteratori personalizzati

Hai usato gli iteratori fin da `bird-survey`.
Ora ne scriverai uno.

## yield

Un iteratore assomiglia a una routine con due differenze: il suo nome termina con `!` e passa i valori con `yield` invece che con `return`.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield` dà un valore al ciclo che ha chiamato l'iteratore e poi **aspetta**.
Quando quel ciclo riprende, l'iteratore continua da subito dopo il `yield`, con tutto esattamente come l'aveva lasciato: le sue variabili, il suo ciclo, la sua posizione.

Ecco cos'è un iteratore: una routine che può fermarsi a metà e poi riprendere.
Un impasto che raddoppia di dimensioni ogni ora ha dimensione 50, poi 100, poi 200, e `size` ricorda a che punto era arrivato:

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!` non termina mai da solo; il ciclo qui si ferma quando termina `times!`.

## Come termina

Un iteratore può terminare in due modi.

**Esaurirsi.**
Quando il ciclo interno dell'iteratore finisce, o la routine raggiunge la sua fine, è tutto finito: e il ciclo che l'ha chiamato termina immediatamente.

**quit.**
`quit` lo fa terminare lì per lì, senza passare alcun valore.

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

Questo passa le dimensioni dei vassoi che entrano in un forno finché il successivo non ci starebbe, e poi si ferma.
Se i vassoi finiscono prima, termina anche in quel caso.
`quit` sta a un iteratore come `return` sta a una routine, con la differenza che non porta con sé alcun valore: non c'è più nulla da passare.

## once

Un argomento contrassegnato con `once` viene calcolato una sola volta, all'avvio del ciclo, invece che a ogni giro:

```sather
   rising!(once start : INT) : INT is
```

Usalo per tutto ciò che non cambia da un giro all'altro, cioè per la maggior parte degli argomenti.
Gli iteratori della libreria lo fanno: `upto!(once i : SAME)`.

## Iteratori senza valore

Un iteratore non deve per forza passare qualcosa.
`times!` è uno di questi, e può esserlo anche un iteratore creato da te:

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

Un `yield` da solo non passa nulla e lascia semplicemente girare il ciclo.

## Dove risiede la posizione

Ogni *punto del programma* che chiama un iteratore mantiene la propria posizione: ecco perché chiamare due volte lo stesso iteratore nel corpo di un ciclo lo percorre due volte.
Ora capisci perché: le due chiamate sono due routine distinte, entrambe in pausa.
