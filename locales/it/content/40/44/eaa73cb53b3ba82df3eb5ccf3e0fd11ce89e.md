# Gli array

Gli array di Tcl sono tabelle hash associative (da chiave stringa a valore) implementate a livello di variabile. Ogni elemento `arr(key)` si comporta come una variabile a sé: puoi applicargli direttamente `set`, `append`, `lappend`, `incr` e `unset`.

## Sintassi degli array e sostituzione delle chiavi

All'interno di `$arr(key)` o di `set arr(key) value`, Tcl esegue la sostituzione delle variabili e dei comandi su `key`, ma non la separazione delle parole:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Evita di mettere tra virgolette le chiavi dentro le parentesi (`$qty("red apple")` cerca una chiave il cui nome include letteralmente i caratteri di virgoletta doppia!). Se vuoi interpolare un elemento di un array subito prima di lettere o cifre, racchiudi l'intero riferimento tra parentesi graffe: `${qty(red apple)}kg`.

## Sottocomandi principali di `array`

- `array set arrName list`: popola `arrName` a partire da una lista di coppie chiave-valore di lunghezza pari. Chiamare `array set arrName {}` crea un array vuoto se `arrName` non esiste ancora.
- `array get arrName ?pattern?`: esporta le voci corrispondenti come lista piatta di coppie chiave-valore (l'ordine non è specificato).
- `array names arrName ?mode? ?pattern?`: restituisce le chiavi corrispondenti (`-exact`, `-glob` o `-regexp`; il valore predefinito è `-glob`).
- `array size arrName`: restituisce il numero di elementi (`0` se `arrName` non esiste).
- `array exists arrName`: restituisce `1` se `arrName` è un array, `0` se è uno scalare o non esiste.
- `array unset arrName ?pattern?`: elimina gli elementi corrispondenti, oppure elimina l'intera variabile array quando `pattern` è omesso.
- `array default set arrName value` (Tcl 9 / 8.7): imposta un valore predefinito che viene restituito quando si legge una chiave mancante tramite `$arrName(missing)`.

## Il debug con `parray` e l'array globale `env`

`parray arrName ?pattern?` stampa sullo standard output ogni elemento corrispondente di `arrName`, ordinato per chiave: è comodo durante il debug interattivo in `tclsh`.

Tcl espone le variabili d'ambiente del processo tramite l'array globale predefinito `env`:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Modificare `env(VAR)` aggiorna l'ambiente ereditato dai processi figli avviati da Tcl.

## Passare gli array e scegliere tra `array` e `dict`

Dato che gli array non sono valori, non puoi scrivere `return $myArray` né passare `$myArray` come argomento di una procedura. Puoi invece:

1. convertire tra array e lista/dict con `array get` e `array set`, oppure
2. passare il **nome** dell'array e collegarlo nella procedura chiamata con `upvar`.

Nel Tcl moderno (dalla 8.5 in poi e nella 9.x), preferisci `dict` per i dati strutturati che attraversano le procedure per valore o che richiedono un annidamento, e usa `array` per le tabelle locali modificabili, per `env` o per i binding basati su variabili (come `-textvariable` o `vwait`).
