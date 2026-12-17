# Istruzioni

Hai un'improvvisa voglia di pancake.
Come persona moderna e con inclinazioni tecniche, decidi di scrivere uno script bash che stampi la tua lista della spesa.

La lista della spesa completa è salvata in un file.
Passa il nome del file allo script come primo argomento della riga di comando.
Il codice iniziale salva questo argomento nella variabile `shopping_list_file`; le variabili saranno trattate più avanti.
Ogni attività si aggiunge allo stesso script, quindi conserva l'output delle attività precedenti.
Non stampare nulla che non sia l'output richiesto.

Esegui lo script con:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Stampa il nome della lista della spesa

Usa `head`, `awk` o `sed` (o qualsiasi altro strumento che conosci) per stampare solo la prima riga di `"$shopping_list_file"`.
Leggi il nome dal file invece di stampare un nome scritto nel codice con `echo`.
Non serve studiare a fondo questi strumenti per questo esercizio: i suggerimenti forniscono i comandi adatti.

Con il file fornito, l'output dovrebbe essere:

```text
Ingredients for pancakes
```

## 2. Conta gli ingredienti

Prima di uscire, sei curioso di sapere quanti articoli ci sono in questa lista della spesa.
Non ti serve un conteggio esatto degli ingredienti: il numero totale di righe del file è un'approssimazione sufficiente.

Usa `wc` per contare le righe di `"$shopping_list_file"`.
Stampa una riga vuota dopo il nome della lista della spesa e prima di questo conteggio.

Con il file fornito, questa attività aggiunge il seguente output dopo quella riga vuota:

```text
21 shopping-list.txt
```

## 3. Stampa la sostituzione del latticello

Arrivi al negozio e scopri che il latticello è finito.
Per fortuna, la sezione delle sostituzioni dice che puoi usare del latte normale.

Dopo il conteggio delle righe, stampa una riga vuota.
Poi usa `echo` per stampare la seguente frase:

```text
The substitution for buttermilk is    regular milk
```

I quattro spazi tra `is` e `regular milk` sono intenzionali.
L'output deve corrispondere esattamente.
