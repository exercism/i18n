# Informazioni

Il modulo `re` riconosce le **Parsing Expression Grammars** (PEG) scritte come testo.
Si basa sulla libreria LPeg e si carica con `require 're'`.
Le PEG possono fare cose che i pattern Lua non sanno fare: scegliere tra alternative, ripetere gruppi, guardare avanti e riconoscere strutture annidate.

## Funzioni

| Funzione | Risultato |
| --- | --- |
| `re.match subject, pattern, init` | per una corrispondenza che inizia da `init` (predefinito 1): le catture o, se non ci sono catture, la posizione dopo la corrispondenza |
| `re.find subject, pattern, init` | le posizioni di inizio e fine della prima corrispondenza a partire da `init`; le catture non vengono restituite |
| `re.gsub subject, pattern, repl` | il soggetto con ogni corrispondenza sostituita |
| `re.compile pattern, defs` | un oggetto pattern riutilizzabile |

`match` e `find` restituiscono `nil` in caso di fallimento.
`match` è **ancorata**: prova solo nella posizione iniziale.
Il pattern non deve necessariamente consumare l'intero soggetto, quindi terminalo con `!.` quando deve farlo.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

L'argomento `repl` di `re.gsub` può essere una stringa, una tabella o una funzione.
In una stringa, `%1` indica la prima cattura e `%0` l'intera corrispondenza; usa `%0` quando il pattern non ha catture.
Una tabella viene consultata con la prima cattura, o con l'intera corrispondenza, e un risultato `nil` lascia la corrispondenza invariata.
A differenza di `string.gsub`, una funzione non deve restituire `nil` o `false`, e una tabella non deve contenere `false`, altrimenti `re.gsub` genera un errore.
Restituisci la corrispondenza stessa per lasciarla invariata.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Sintassi

Gli spazi bianchi tra le parti di un pattern vengono ignorati e `--` avvia un commento.

| Pattern | Corrisponde a |
| --- | --- |
| `'text'`, `"text"` | testo letterale; non ci sono sequenze di escape tra le virgolette |
| `[abc]`, `[a-z]`, `[^a-z]` | un carattere presente o non presente in un insieme |
| `.` | un carattere qualsiasi |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | lettera, cifra, lettera o cifra, spazio bianco, lettera minuscola, lettera maiuscola, punteggiatura, cifra esadecimale, carattere di controllo; una lettera maiuscola nega |
| `%nl` | un carattere di nuova riga |
| `p q` | sequenza |
| `p / q` | scelta ordinata |
| `p?`, `p*`, `p+` | opzionale, zero o più, uno o più |
| `p^n`, `p^+n`, `p^-n` | esattamente, almeno, al massimo `n` |
| `&p`, `!p` | predicato positivo, predicato negativo |
| `(p)` | raggruppamento |
| `name`, `<name>` | una regola della grammatica; le due forme hanno lo stesso significato |

Per far corrispondere un carattere di virgoletta, racchiudilo nell'altro tipo di virgoletta.

Diverse abitudini dei pattern Lua non si trasferiscono:

- Le parentesi servono solo a raggruppare; usa `{ }` per catturare.
- `%` non può fare escape di un carattere di punteggiatura, nemmeno all'interno di un insieme.
- Non esiste la ripetizione con `$` o `-`; usa `!.` per la fine del soggetto.
- `^` si usa per i conteggi e, all'interno di un insieme, per negarlo.

In un insieme, una classe seguita da una lettera, una cifra o `_` viene letta come un nome più lungo, quindi `[%d_]` è un errore.
Metti quei caratteri prima della classe: `[_%d]`.

## Semantica delle PEG

Un pattern Lua può restituire caratteri e riprovare quando il resto del pattern fallisce.
Una PEG non può tornare indietro in una scelta o in una ripetizione che ha già avuto successo.

In `p / q`, una volta che `p` ha successo, `q` non viene mai provato, anche se qualcosa più avanti fallisce:

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

Anche la ripetizione è **possessiva**: prende tutto ciò che può e non restituisce nulla.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Usa i predicati per indicare dove deve fermarsi una ripetizione, ad esempio `(!'end' .)*`.

Un predicato guarda avanti senza consumare nulla: `&p` ha successo solo se `p` corrisponde qui, e `!p` ha successo solo se `p` non corrisponde.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

Non c'è un'opzione per ignorare la distinzione tra maiuscole e minuscole.
Scrivi entrambi i casi, ad esempio `[Oo][Kk]`, oppure converti prima il soggetto in minuscolo.

## Grammatiche

Una grammatica è un elenco di regole `name <- pattern`.
La corrispondenza inizia con la prima regola.
Le regole possono essere ricorsive, quindi descrivere strutture annidate è semplice:

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Una regola deve consumare qualcosa prima di chiamare se stessa.
Una regola come `sum <- sum '+' %d+` è **ricorsiva a sinistra** e `re` la rifiuta.
Scrivila invece con una ripetizione: `sum <- %d+ ('+' %d+)*`.

Una stringa `[[...]]` termina al primo `]]`, quindi usa `[=[...]=]` per un pattern che contiene `]]`.

## Catture

| Pattern | Produce |
| --- | --- |
| `{p}` | il testo corrispondente a `p`, seguito da eventuali catture al suo interno |
| `{}` | la posizione corrente |
| `{\| p \|}` | una tabella con le catture in `p` |
| `{:name: p :}` | la cattura di `p` (o il testo corrispondente se non ne ha), memorizzata sotto `name` nella tabella che la contiene |
| `{~ p ~}` | il testo corrispondente a `p`, con ogni cattura interna sostituita dal suo valore |
| `=name` | corrisponde allo stesso testo catturato dal gruppo `name` |
| `p -> 'text'` | la stringa, con `%1`, `%2`, ... sostituiti dalle catture |
| `p -> number` | solo la cattura con quel numero |
| `p -> {}` | una tabella con le catture, come `{\| p \|}` |
| `p -> name` | il risultato della funzione `name`, o una consultazione se `name` è una tabella |

### Catture con nome

I gruppi con nome costruiscono tabelle con chiavi:

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Sostituzione

`{~ ~}` copia il testo corrispondente, sostituendo le parti catturate:

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Riferimenti all'indietro

`=name` richiede di nuovo lo stesso testo.
Qui sotto, `! =quote .` significa «qualsiasi carattere che non sia la virgoletta di apertura»:

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Definizioni

Il secondo argomento di `re.compile` è una tabella di valori che la grammatica può nominare.
`re.match` non ne accetta uno, quindi compila prima.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Anche un nome dopo `%` proviene da questa tabella, quindi puoi riutilizzare un pattern compilato:

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Catture durante la corrispondenza

`p => name` chiama la funzione **durante la corrispondenza**, come `name(subject, position, ...)`.
`position` è subito dopo il testo corrispondente a `p`, e `...` sono le sue catture, oppure l'intera corrispondenza se non ne ha.
Restituire `true` accetta la corrispondenza, mentre `false` o `nil` la rifiutano.
Le catture di `p` non vengono restituite da `match`:

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Accumulare

`p >> name` combina le catture da sinistra a destra.
Si applica dopo una cattura precedente, che costituisce il valore iniziale.
La funzione viene chiamata con il valore accumulato finora e le catture di `p`, e il suo risultato diventa il nuovo valore:

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Quando usare cosa

I pattern Lua bastano per trovare o sostituire forme semplici e non richiedono alcuna libreria.
Ricorri a `re` quando ti servono alternative, gruppi ripetuti, lookahead o annidamento.
Per costruire pattern a partire da valori MoonScript invece che da testo, usa la libreria LPeg sottostante.
