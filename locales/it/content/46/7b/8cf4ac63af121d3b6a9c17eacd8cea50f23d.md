# Test

Ogni esercizio ha un programma di test, `test.sno`.
Legge il file della soluzione, lo compila con `CODE` e lo esegue una volta per ogni caso di test.

Prima di ogni esecuzione, il programma di test imposta le variabili che la soluzione legge: quelle il cui nome inizia con `INPUT.`, come `INPUT.YEAR`, e `PROPERTY`, il nome della proprietà sottoposta a test.
La soluzione lascia la sua risposta in `RESULT`.
Lo stub di ogni esercizio mostra le variabili di input che usa.

## Eseguire i test

Dalla cartella dell'esercizio, esegui:

```shell
snobol4 test.sno
```

Il programma stampa una riga per ogni test, che termina con `... OK` o `... FAIL`, e poi un riepilogo come `9 tests. 9 passes, 0 failures.`.
Il suo stato di uscita è il numero di fallimenti.

Per eseguire solo alcuni test, indica i loro numeri:

```shell
snobol4 test.sno 2 5 7
```

Per elencare i test e i loro numeri:

```shell
snobol4 test.sno -list
```

## Eseguire la soluzione da sola

La prima riga di ogni stub legge l'input dalla tastiera quando esegui la soluzione da sola:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

Il programma di test imposta `DESCRIPTION`, quindi durante i test `IDENT` fallisce e la riga non fa nulla.
Per vedere la risposta quando esegui `snobol4 leap.sno` e digiti un anno, aggiungi `OUTPUT = RESULT` subito prima della riga `END`.

## Scrivere la soluzione

- Tieni l'intera soluzione sopra la riga `END` del file della soluzione.
- Non saltare a `END` dalla soluzione.
  Lascia che esegua l'ultima istruzione e termini lì, oppure salta a un'etichetta tua posta subito prima di `END`.
- Le righe di commento, che iniziano con `*`, e le righe di continuazione, che iniziano con `+` o `.`, funzionano come in qualsiasi programma SNOBOL4.
- Le variabili conservano i loro valori da un test all'altro, quindi imposta ogni variabile prima di usarla.
