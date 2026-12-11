# Suggerimenti

## Generale

- Usa `string match ?-nocase? pattern string` per tutte le attività.
- Racchiudi sempre tra parentesi graffe `{...}` i pattern glob letterali, così Tcl non interpreta `[...]` o `\` prima che venga eseguito `string match`.
- Consulta la [pagina di manuale di `string` di Tcl][tcl-string] per tutti i dettagli sulla sintassi di `string match` e dei glob.

## 1. Verifica la corrispondenza di un percorso con un pattern glob

- Passa `$pattern` e `$path` direttamente a `string match`.

## 2. Verifica la corrispondenza di un percorso senza distinguere maiuscole e minuscole

- Passa l'opzione `-nocase` prima di `$pattern` e `$path` in `string match`.

## 3. Verifica la presenza di un percorso API con versione

- Combina il prefisso letterale `/api/v`, una classe di caratteri a una sola cifra `[0-9]`, una `/` letterale e `*` per qualsiasi parte finale del percorso.

## 4. Rileva una rotta con carattere jolly

- Esegui l'escape dell'asterisco letterale con `\*` e circondalo con i caratteri jolly `*` su entrambi i lati, per trovare una corrispondenza in qualsiasi punto di `$route`.

## 5. Valida un tag tra parentesi quadre

- Esegui l'escape delle parentesi quadre di apertura e di chiusura come `\[` e `\]`.
- Combina `?` (un carattere) con `*` (zero o più caratteri) tra le parentesi quadre, per richiedere almeno un carattere all'interno.

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
