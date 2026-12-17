# Suggerimenti

## Generale

- Leggi le [pipeline][pipelines] e gli [elenchi di comandi][lists] nel manuale di Bash.
- Ogni comando in una pipeline legge l'output del comando che lo precede.
- I comandi `grep`, `cut`, `sort`, `uniq`, `head` e `tail` svolgono ciascuno un piccolo compito.
  Leggi le loro pagine di manuale per trovare le opzioni che ti servono.
- Prova ogni pipeline un comando alla volta.
  Aggiungi il comando successivo solo quando l'output ottenuto finora sembra corretto.

## 1. Elenca le sorgenti degli errori

- Tieni solo le righe che hanno `ERROR` come livello.
- Usa `cut` per selezionare un campo e specificagli quale carattere separa i campi.
- `sort` ha un'opzione per rimuovere le righe duplicate.

## 2. Trova il livello più comune

- Inizia selezionando il livello di ogni voce.
- `uniq` confronta solo le righe adiacenti, quindi ordina prima le righe.
- `uniq` può stampare il conteggio delle righe che combina.
  In questo modo il conteggio finisce davanti a ogni riga, dopo alcuni spazi.
- Ordina di nuovo le righe con i conteggi, questa volta in ordine numerico, così il conteggio più grande viene per primo.
- `head` prende le righe dall'inizio del suo input.
- Rimuovi il conteggio dall'output.
  `tr` può comprimere gli spazi ripetuti in uno solo, e poi `cut` può selezionare un campo.

## 3. Mostra gli errori recenti

- Inizia con lo stesso `grep` della prima attività.
- `tail` prende le righe dalla fine del suo input, e la sua opzione vuole il numero di righe da prendere.
- Per stampare la sorgente e il messaggio, `cut` può selezionare un intervallo di campi: un numero seguito da un trattino seleziona quel campo e tutti i campi successivi.

## 4. Lancia l'allarme

- `grep` ha un'opzione che gli fa stampare nulla.
  Il suo stato di uscita può servire a capire se ha trovato qualcosa.
- L'operatore `&&` esegue il comando successivo solo se quello precedente è riuscito.
- Lo stato di uscita di un elenco di comandi è lo stato di uscita dell'ultimo comando eseguito.
  Se `grep` non trova nulla, il suo stato di uscita non è zero.

## 5. Controlla il file di log

- Usa lo stesso `grep` silenzioso dell'attività precedente, con un'opzione che consente a un unico pattern di corrispondere all'una o all'altra parola.
- L'operatore `||` esegue il comando successivo solo se quello precedente non è riuscito.
- Il comando `exit` termina lo script.
  Accetta un argomento facoltativo che ne imposta lo stato di uscita, e in mancanza usa lo stato di uscita precedente.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
