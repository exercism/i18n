# Suggerimenti

## Generale

- Definisci la classe con `oo::class create RemoteControlCar { ... }`.
- Ogni oggetto ha il proprio namespace, quindi usare `variable` dentro i corpi di `constructor` e `method` mantiene separato lo stato di ogni auto.
- Consulta il [manuale Tcl di oo::class][class-man], il [manuale Tcl di my][my-man] e il [manuale Tcl di self][self-man] per tutti i dettagli.

## 1. Crea un'auto radiocomandata nuova di zecca

- Dichiara `constructor {} { ... }` dentro il corpo della classe `RemoteControlCar`; viene eseguito automaticamente quando un'auto viene creata con `new` o `create`.
- `variable` accetta un valore iniziale opzionale (`variable name value`), quindi puoi dichiarare e inizializzare ogni variabile di istanza con un solo comando dentro il costruttore.

## 2. Mostra la distanza percorsa

- I metodi non vedono automaticamente le variabili di istanza dichiarate nel costruttore; usa `variable` dentro `distanceDisplay` per collegare `distance` allo scope del metodo.
- Una volta collegata, interpolala nella stringa da mostrare descritta nelle istruzioni.

## 3. Mostra la percentuale della batteria

- Collega `battery` a `batteryDisplay` con `variable`, proprio come hai fatto per `distance`.
- Gestisci prima il caso della batteria scarica con un controllo condizionale, e per il resto formatta la percentuale rimanente (le parentesi graffe come `${battery}` tengono il nome della variabile ben separato dal `%` finale).

## 4. Guida l'auto

- Collega sia `battery` che `distance` in `method drive {}` con `variable`.
- Proteggi gli aggiornamenti con `if {$battery > 0}` e usa `incr` per aggiornare `distance` e `battery`.

## 5. Riporta lo stato e l'identità dell'oggetto

- Dentro un metodo, `my` invoca un altro metodo sull'oggetto corrente, quindi `status` può riutilizzare `distanceDisplay` e `batteryDisplay` e combinare i loro risultati.
- Chiamato senza argomenti, `self` restituisce il nome del comando dell'oggetto corrente, che `carName` può restituire direttamente.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
