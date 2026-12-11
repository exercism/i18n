# Introduzione

## Gestione degli errori

In Tcl, gli errori non sono speciali oggetti eccezione: sono **codici di ritorno** accompagnati da un messaggio di errore e da metadati.
Oltre al suo risultato normale (il valore prodotto da `return` o dall'ultimo comando), ogni comando produce anche un codice di stato interno intero: `0` (`ok`) per il completamento normale e `1` (`error`) quando si verifica un errore.
Di norma vedi solo il valore del risultato, perché Tcl gestisce `0` (`ok`) in modo silenzioso.
Quando però un comando produce un codice di errore (`1`), Tcl interrompe l'esecuzione normale e risale lo stack delle chiamate finché un gestore `try` o `catch` lo intercetta o lo script termina.

### Sollevare errori (`error`, `throw` e `return -code error`)

Tcl offre tre modi principali per segnalare un errore:

- `error message` solleva un errore generico con il messaggio indicato.
- `throw typeWords message` solleva un errore con un codice di errore strutturato (parole separate da spazi tra parentesi graffe, come `{INPUT INVALID_PORT}`) e un `message` leggibile da una persona.
- `return -code error -errorcode typeWords message` restituisce un errore direttamente da una procedura, con metadati opzionali.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Usa `throw` (o `return -code error -errorcode ...`) ogni volta che chi chiama deve distinguere programmaticamente categorie specifiche di errore.

### Gestione strutturata con `try`

Il comando `try` valuta un corpo e smista ai rami `trap`, `on` e `finally`:

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` intercetta gli errori il cui `-errorcode` inizia con `pattern` (per esempio, `trap {INPUT}` intercetta `{INPUT INVALID_PORT}`).
  I rami vengono controllati in ordine, quindi metti i pattern più specifici prima di quelli generali.
- `on code {msgVar}` fa corrispondenza in base al codice di ritorno (`ok`, `error`, `return`, `break`, `continue` o un intero).
  `on error` cattura qualsiasi errore, indipendentemente dal suo `-errorcode`.
- `finally body` viene eseguito sempre dopo che `try` (e l'eventuale gestore corrispondente) ha finito, sia che sia andato a buon fine sia che abbia sollevato un errore.

La lista di variabili `{msgVar}` può anche essere `{}` se non ti serve il messaggio, oppure `{msgVar optsVar}` per catturare anche un dizionario di opzioni (i dizionari sono trattati altrove nel percorso di apprendimento).

### Soppressione rapida con `catch`

Per controlli semplici, `catch` valuta uno script e restituisce il suo codice di ritorno numerico (`0` per `ok`, `1` per `error`).
Memorizza anche il risultato dello script (o il messaggio di errore) in una variabile opzionale:

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Per una gestione degli errori a più rami o per garanzie di pulizia, preferisci `try` a `catch`.
