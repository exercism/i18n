# Suggerimenti

## Generale

- Ogni attività confronta un valore con un elenco fisso: è proprio a questo che serve `case`.
- Ogni `case` ha bisogno di un `else`, anche quando i rami che lo precedono sembrano completi. Senza, un valore che non corrisponde a nulla blocca il programma.

## 1. La tariffa per una zona

- Tre rami `when` e un `else`. L'`else` copre tutti i numeri che non sono una zona.
- La zona 0 e una zona sconosciuta non costano nulla, ma sono casi diversi: scriverli come rami separati dice esattamente cosa si intende.

## 2. Che tipo di biglietto?

- Due delle lettere danno la stessa risposta, quindi condividono un unico ramo, elencate con una virgola tra loro.
- Virgolette singole: l'argomento è di tipo `CHAR`, non `STR`.

## 3. Che tipo di giorno?

- Due rami: uno elenca due giorni e l'altro cinque.
- Le stringhe si confrontano con `=` come i numeri, quindi funzionano in un `case` senza modifiche.

## 4. Il tetto giornaliero

- Hai già una routine che trasforma un giorno in un tipo di giorno. Chiamala, poi usa `case` sulla risposta.
- Farlo in questo modo significa scrivere l'elenco dei giorni una sola volta. Ripeterlo qui è l'errore che questa attività è costruita per far emergere.
