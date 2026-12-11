# Suggerimenti

## Generali

- Racchiudi sempre tra parentesi graffe le espressioni di condizione di `for` e `while` (`for {set i 0} {$i < $len} {incr i}` e `while {$days < $len}`) e non avvolgere le sottoespressioni all'interno delle condizioni in `[expr {...}]`.
- Preferisci `foreach` quando devi visitare in ordine ogni elemento di un array, e `for` quando lavori con limiti di indice specifici o passi personalizzati.
- I comandi di ciclo di Tcl restituiscono `""`, quindi inizializza una variabile accumulatore prima del ciclo e restituiscila dopo.
- Vedi il [concetto dei cicli][loops], il [concetto degli array][lists] e le pagine ufficiali del manuale di Tcl 9.0 per [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] e [`continue`][tcl-continue].

## 1. Calcola il numero totale di uccelli in visita

- Usa `foreach` per iterare su ogni conteggio giornaliero in `$birdsPerDay` (passando come primo argomento un nome di variabile senza `$`).
- Aggiungi il conteggio di ogni giorno a un totale progressivo con `incr`.

## 2. Calcola il numero di uccelli in visita in una settimana specifica

- Calcola l'indice iniziale per `$week` con `expr {($week - 1) * 7}` e l'indice finale, escluso, come `7` giorni dopo.
- Usa un ciclo `for` dall'indice iniziale a quello finale, accedendo a ogni elemento con `lindex`.

## 3. Correggi un errore di conteggio

- Ricorda che `incr` accetta un argomento di passo (`incr i 2`), che puoi mettere direttamente nello script `next` di un ciclo `for`.
- Leggi l'elemento corrente con `lindex`, aggiungi `1` e aggiorna la variabile locale `birdsPerDay` all'indice `$i` con `lset`.

## 4. Trova quanti giorni sono serviti per raggiungere un numero obiettivo di uccelli

- Gestisci subito il caso `$target <= 0` restituendo `0`.
- Usa un ciclo `while` che prosegue finché in `$birdsPerDay` ci sono ancora giorni e il totale cumulato è ancora inferiore a `$target` (oppure esci prima con `break` quando `$total >= $target`).
- Quando il ciclo termina, controlla se `$total` ha raggiunto `$target` per decidere se restituire il numero di giorni o `-1`.

## 5. Somma i conteggi degli uccelli nei giorni intensi prima di un'interruzione della telecamera

- Itera su `$birdsPerDay` con `foreach` per esaminare il conteggio di ogni giorno.
- Se il conteggio è `-1`, esci subito dal ciclo con `break`.
- Se il conteggio è inferiore a `5`, salta il resto dell'iterazione con `continue` prima di sommarlo al totale dei giorni intensi.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
