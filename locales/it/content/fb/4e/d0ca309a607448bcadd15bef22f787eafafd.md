# Booleani

In Tcl, i risultati booleani canonici sono rappresentati dagli interi `1` (vero) e `0` (falso).
Allo stesso tempo, i comandi e le espressioni Tcl accettano un ricco insieme di stringhe booleane senza distinzione tra maiuscole e minuscole.
Tcl memorizza nella cache una rappresentazione interna booleana nativa dopo il primo controllo, così che le valutazioni ripetute restino veloci.

## Vocabolario booleano e veridicità

Tcl riconosce due categorie di valori parzialmente sovrapposte nei contesti booleani, a seconda del comando usato:

| Categoria | Valori veri | Valori falsi | Accettati da |
| --- | --- | --- | --- |
| Letterali booleani | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Numeri arbitrari | Qualsiasi intero o numero in virgola mobile diverso da zero (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (non `string is boolean`) |

Le parole booleane **non distinguono tra maiuscole e minuscole** (`True`, `YES`, `oFf`), e Tcl accetta anche qualsiasi **prefisso non ambiguo** di una parola booleana (`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

La singola lettera `"o"` viene rifiutata (`expected boolean value but got "o"`) perché è ambigua tra `on` e `off`.
Nel codice che scrivi, preferisci i valori canonici `1`/`0` o le parole complete `true`/`false` per chiarezza; la corrispondenza per prefisso esiste soprattutto per gestire input interattivi o di configurazione.

~~~~exercism/note
Perché Tcl accetta `yes`/`no`, `on`/`off` e prefissi abbreviati come booleani?
Tcl è nato nel 1988 come linguaggio di comandi interattivo incorporato negli strumenti delle workstation, quindi `yes`/`no` e le scorciatoie per prefisso (`y`, `n`, `t`, `f`) erano integrati per risparmiare digitazione al prompt dei comandi.
`on` e `off` furono aggiunti nel 1992 durante i primi sviluppi di Tk, per allinearsi ai file di risorse X11 (`.Xdefaults`) e alle opzioni in stile interruttore dei widget e dei canali.
~~~~

### Le «bareword» in `expr`

Dentro `expr {...}`, le parole non racchiuse tra virgolette vengono normalmente rifiutate come errori di sintassi (`invalid bareword`), con due eccezioni: le parole booleane riconosciute (compresi i loro prefissi non ambigui) e i valori in virgola mobile `Inf`/`NaN`.
Questo permette a `true`, `false`, `yes`, `no`, `on` e `off` di comparire direttamente come letterali nelle espressioni tra parentesi graffe:

```tcl
puts [expr {true && !off}]
# => 1
```

## Operatori logici e precedenza in `expr`

`expr` mette a disposizione tre operatori logici, elencati dal più alto al più basso grado di precedenza:

| Operatore | Arietà | Precedenza | Descrizione |
| --- | --- | --- | --- |
| `!` | Prefisso unario | Massima | NOT logico (`1` se l'operando è falso, `0` se è vero) |
| `&&` | Infisso binario | Intermedia | AND logico con valutazione a corto circuito |
| `\|\|` | Infisso binario | Minima | OR logico con valutazione a corto circuito |

Tutti e tre gli operatori restituiscono sempre `1` o `0`:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Valutazione a corto circuito

`&&` e `||` valutano prima l'operando di sinistra e valutano quello di destra solo se necessario:

- In `a && b`, se `a` è falso, `expr` restituisce subito `0` senza valutare `b`.
- In `a || b`, se `a` è vero, `expr` restituisce subito `1` senza valutare `b`.

La valutazione a corto circuito ti permette di proteggere un'espressione che altrimenti fallirebbe con un input non valido:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Poiché `[string is boolean -strict $raw]` restituisce `0`, `expr` non tenta mai di interpretare `$raw` come un booleano.

### Normalizzare i valori con `bool()`

Un `expr` con un solo operando restituisce l'operando senza convertirlo (`expr {"true"}` vale `"true"` e `expr {42}` vale `42`).
Quando una procedura deve restituire un `1` o uno `0` canonico a partire da una variabile che potrebbe contenere `"yes"`, `"false"` o un numero non booleano, avvolgila in `bool()` (che corrisponde a `::tcl::mathfunc::bool`) oppure nega due volte con `!!`:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Operatori logici e operatori bit a bit

Non confondere gli operatori logici `&&` e `||` con quelli bit a bit a singolo carattere `&` e `|`:

- `&&` e `||` accettano qualsiasi parola booleana o numero, valutano a corto circuito e restituiscono sempre `1` o `0`.
- `&` e `|` accettano **solo interi** (falliscono con `"true"` o `1.5`), valutano **entrambi** i lati in modo immediato e calcolano un risultato bit a bit (`expr {2 & 1}` vale `0`, anche se sia `2` sia `1` sono considerati veri!).

## Ispezionare le stringhe booleane con `string is`

Per validare un testo non attendibile senza generare un'eccezione, usa la famiglia di comandi `string is`:

- `string is boolean ?-strict? string`: restituisce `1` se `string` è un letterale booleano valido, `0` altrimenti.
- `string is true ?-strict? string`: restituisce `1` se `string` è un letterale vero valido (`1`, `true`, `yes`, `on` o un prefisso non ambiguo).
- `string is false ?-strict? string`: restituisce `1` se `string` è un letterale falso valido (`0`, `false`, `no`, `off` o un prefisso non ambiguo).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Comportamenti chiave da ricordare:

- **Passa sempre `-strict` per la validazione**: storicamente, `string is <class> ""` restituisce `1` su una stringa vuota, così i campi dei moduli interattivi possono restare vuoti mentre vengono digitati.
  Passando `-strict`, le stringhe vuote restituiscono `0`.
- **Solo il vocabolario booleano**: a differenza di `expr` e `bool()`, `string is boolean` rifiuta gli interi e i numeri in virgola mobile generici come `2`, `-1`, `0x1` o `0.0`.

## Errori comuni

- **Confrontare i booleani con `==`**: non scrivere mai `expr {$flag == true}` o `expr {$flag == 1}`.
  In Tcl, `==` esegue un confronto numerico solo quando entrambi gli operandi sono numeri; altrimenti confronta le stringhe, quindi sia `expr {"true" == 1}` sia `expr {"yes" == "true"}` valgono `0`!
  Scrivi `expr {bool($flag)}` (o `expr {!$flag}` per la negazione) e confronta due booleani per verificarne l'equivalenza logica con `expr {bool($a) == bool($b)}`.
- **Aspettarsi che un `expr {$flag}` con un solo argomento restituisca `1` o `0`**: `expr {$flag}` restituisce `"true"` se `$flag` è `"true"`.
  Usa `expr {bool($flag)}` quando serve un valore restituito pari a `1` o `0`.
- **Dimenticare `-strict` in `string is boolean`**: `[string is boolean ""]` vale `1`, mentre `expr {bool("")}` genera un errore.
  Scrivi sempre `string is boolean -strict $val`.
- **Usare `&` o `|` invece di `&&` o `||`**: i singoli `&` e `|` sono operatori bit a bit sugli interi che non valutano a corto circuito e non accettano parole come `"true"`.
