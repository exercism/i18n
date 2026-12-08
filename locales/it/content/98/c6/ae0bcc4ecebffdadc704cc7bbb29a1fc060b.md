# Raggruppamento e sostituzione

L'intera sintassi di Tcl è governata da un piccolo insieme di 12 regole noto come [**Dodekalogue**][dodekalogue].
La maggior parte dei linguaggi usa regole sintattiche separate per parole chiave, operatori e letterali stringa.
Tcl, invece, analizza ogni script in comandi fatti di parole, applica raggruppamento e sostituzione a quelle parole in un'unica passata da sinistra a destra e passa le parole risultanti a ciascun comando.

## Parole e confini del raggruppamento

Per impostazione predefinita, gli spazi bianchi (spazi e tabulazioni) separano le parole, mentre i caratteri di nuova riga o i punti e virgola (`;`) separano i comandi.
Per includere spazi, caratteri di nuova riga o punti e virgola all'interno di una singola parola, devi racchiuderla tra parentesi graffe `{}` o virgolette doppie `""`.

Una regola cruciale di Tcl è che virgolette e parentesi graffe hanno effetto solo quando compaiono come **primo carattere** di una parola.
Se `"` o `{` compare nel mezzo di una parola, Tcl lo tratta come un normale carattere letterale:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Parentesi graffe (`{}`): raggruppamento differito e letterale

Le parentesi graffe raggruppano tutto fino alla parentesi graffa di chiusura corrispondente in un'unica parola, senza eseguire sostituzioni di variabile, di comando o con barra rovesciata:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

Le parentesi graffe annidate dentro `{...}` vengono tracciate e conservate come parte del valore: ecco perché i corpi delle procedure, i blocchi `if` e le espressioni `expr` vengono racchiusi tra parentesi graffe.
Poiché Tcl conta l'annidamento delle parentesi graffe anche dentro `{...}`, ogni parentesi graffa letterale non bilanciata dentro una parola tra parentesi graffe deve essere protetta con una barra rovesciata (`\{` o `\}`).

L'unica eccezione a «nessuna sostituzione dentro le parentesi graffe» è la **barra rovesciata seguita da un a capo** (`\` alla fine esatta di una riga): Tcl sostituisce la barra rovesciata, il carattere di nuova riga e gli eventuali spazi o tabulazioni iniziali della riga successiva con un singolo spazio, anche dentro le parentesi graffe.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Virgolette doppie (`""`): raggruppamento con sostituzione

Le virgolette doppie raggruppano tutto fino alla virgoletta di chiusura corrispondente in un'unica parola, compresi spazi, caratteri di nuova riga e punti e virgola.
A differenza delle parentesi graffe, le virgolette doppie consentono la sostituzione di variabile (`$`), la sostituzione di comando (`[...]`) e la sostituzione con barra rovesciata (`\`) all'interno della parola:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

Il numero di versione esatto può variare a seconda dell'installazione di Tcl.

## Sostituzione di variabile (`$`)

Quando Tcl incontra `$`, legge il nome della variabile e ne sostituisce il valore.
Ci sono due forme:

- `$name`: legge una variabile composta da lettere ASCII, cifre e trattini bassi.
- `${name}`: legge una variabile il cui nome contiene caratteri al di fuori di `[A-Za-z0-9_]`, oppure separa il nome dai caratteri adiacenti.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Sostituzione di comando (`[...]`)

Le parentesi quadre `[...]` eseguono uno script Tcl annidato e sostituiscono l'espressione tra parentesi con il valore restituito dal suo ultimo comando:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

Le sostituzioni di comando possono essere annidate l'una dentro l'altra e non creano nuovi confini tra le parole:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Una sostituzione di comando usata come parola intera è sempre esattamente un argomento, anche quando il suo risultato contiene degli spazi:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Sostituzione con barra rovesciata (`\`)

Una barra rovesciata `\` disattiva il significato speciale del carattere successivo o produce un carattere di controllo o Unicode.
Le sequenze di escape più comuni sono:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: caratteri speciali letterali.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: caratteri di controllo standard.
- `\xHH`: carattere esadecimale a 2 cifre.
- `\uHHHH` e `\UHHHHHHHH`: punti di codice Unicode a 4 e 8 cifre (Tcl 9 supporta senza problemi le sequenze di escape Unicode complete).
- `\` seguito da un a capo: continuazione di riga, che comprime la barra rovesciata, il carattere di nuova riga e l'indentazione iniziale della riga successiva in un unico spazio.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Valutazione in un'unica passata (senza nuova scansione)

Tcl esegue le sostituzioni in un'**unica passata** da sinistra a destra.
Il risultato di una sostituzione di variabile o di comando non viene mai analizzato di nuovo alla ricerca di altri `$`, `[...]` o caratteri che separano le parole:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Poiché Tcl non suddivide di nuovo in base agli spazi i valori sostituiti, una variabile che contiene spazi resta un unico argomento quando viene passata a un comando:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Errori comuni

- **Mettere virgolette o parentesi graffe nel mezzo di una parola**: `set x hello"world"` mantiene le virgolette come caratteri letterali; racchiudi l'intera parola tra virgolette (`"helloworld"`).
- **Dimenticare `\` prima di `$` o `[` letterali dentro le virgolette doppie**: usa le parentesi graffe `{...}` quando non serve alcuna sostituzione, oppure proteggi con `\$` e `\[` dentro `"..."`.
- **Parentesi graffe non bilanciate nei commenti dentro i corpi `proc`**: poiché il corpo di una `proc` è una parola tra parentesi graffe, una `{` o una `}` senza corrispondenza, anche dentro un commento `#`, interrompe l'analisi sintattica se non viene protetta.

  ~~~~exercism/caution
  Questo è un errore che si fa spesso.
  
  A differenza della maggior parte dei linguaggi, Tcl non riconosce i commenti mentre sta cercando la fine di una parola tra parentesi graffe.
  Conta soltanto le parentesi graffe, quindi il testo di un commento viene trattato come qualsiasi altro testo.
  I commenti vengono riconosciuti solo più tardi, quando il corpo viene valutato come script.
  Le parentesi graffe bilanciate in un commento sono innocue, ma una senza corrispondenza manda il conteggio fuori strada:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Una `}` senza corrispondenza chiude il corpo in anticipo, quindi il resto del corpo previsto viene eseguito invece come comandi di primo livello.
  Evita il problema bilanciando le parentesi graffe oppure proteggendole (`\{`, `\}`) nel commento.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
