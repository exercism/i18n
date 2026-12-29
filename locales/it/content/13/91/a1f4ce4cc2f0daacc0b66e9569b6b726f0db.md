# Aggiunta alle istruzioni

## Specifiche di SNOBOL4

Il codice in `binary-search.sno` viene eseguito una volta per ciascun test.
Prima di ogni esecuzione, il test imposta queste variabili:

- `INPUT.ARRAY`, l'array ordinato, una stringa di numeri interi separati da `;`, come `1;3;4;6;8;9;11`
- `INPUT.VALUE`, il valore da trovare, un numero intero

Un array vuoto è la stringa nulla.

Inserisci in `RESULT` la posizione del valore nell'array, come numero.
Il primo elemento si trova alla posizione 0.

Se l'input non è valido, inserisci invece questo messaggio di errore in `RESULT`:

- `value not in array`
