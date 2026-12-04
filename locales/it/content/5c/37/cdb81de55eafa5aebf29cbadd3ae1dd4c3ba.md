# Iterazione sulle liste

Tcl considera l'iterazione sulle liste come un modello generale e componibile, condiviso da `foreach`, `lmap` e `lfilter`.
Insieme a `lseq` per generare intervalli numerici, questi comandi ti permettono di costruire, trasformare, filtrare e attraversare le liste senza contatori di indice manuali né variabili accumulatore modificabili.

## `foreach` con più variabili

Nella sua forma generale, `foreach` accetta una o più coppie di liste di variabili e liste di valori prima del corpo del ciclo:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Quando una lista memorizza record raggruppati in sequenza (come coppie chiave-valore, coordinate o tabelle piatte), passa come `varlist1` una lista di nomi di variabili tra parentesi graffe:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Se la lunghezza della lista non è un multiplo esatto del numero di variabili, le variabili che avanzano nell'ultima iterazione vengono impostate a `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` con più liste

Per scorrere due o più liste all'unisono, alterna gli argomenti lista di variabili e lista di valori prima del corpo:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

Il ciclo esegue tante iterazioni quante ne richiede la lista più lunga.
Le liste più corte restituiscono `""` una volta esauriti i loro elementi.
Puoi anche combinare l'estrazione di più variabili e l'iterazione su più liste in un'unica chiamata a `foreach`:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Trasformare le liste con `lmap`

`lmap` usa la stessa sintassi di `foreach`, ma restituisce una nuova lista che contiene il risultato del corpo di ogni iterazione:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

Usare `continue` dentro `lmap` salta l'aggiunta di un elemento per quell'iterazione, mentre `break` esce prima dal ciclo e restituisce gli elementi raccolti fino a quel momento:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

Preferisci `lmap` invece di inizializzare una lista vuota e chiamare `lappend` dentro `foreach`.
Tieni presente che `lmap` lavora sui valori e non modifica la lista di input.

## Filtrare le liste con `lfilter` (Tcl 9.1)

`lfilter` (introdotto in Tcl 9.1) condivide la stessa sintassi di ciclo:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Valuta `body` a ogni iterazione e mantiene gli elementi per cui lo script restituisce un valore booleano vero:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Aspetti importanti di `lfilter`

- **Il corpo è uno script Tcl, non un'espressione `expr`**: scrivi `{expr {$n > 3}}`, non `{$n > 3}`.
  Un'espressione nuda come `{$n > 3}` prova a chiamare il numero sostituito come nome di comando e fallisce.
- **Raccolta con più variabili e più liste**: quando `lfilter` usa più variabili o più liste, nel risultato viene raccolto solo il valore della **prima variabile della prima lista di variabili**:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` e `break`**: proprio come in `lmap`, `continue` salta l'elemento corrente (senza mantenerlo) e `break` interrompe prima l'iterazione e restituisce gli elementi raccolti fino a quel momento.

## Generare sequenze con `lseq` (Tcl 9.0)

`lseq` (introdotto in Tcl 9.0) genera una lista di numeri (interi o valori in virgola mobile) senza bisogno di un ciclo `for`:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

Puoi anche specificare un passo con `by` o un numero fisso di elementi con `count`:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### Errori comuni con `lseq`

- **Direzione e segno del passo**: `lseq 5 to 1` usa automaticamente un passo di `-1`, ma se fornisci un passo `by` esplicito il cui segno si allontana dal valore finale (come `lseq 1 to 5 by -1`), `lseq` restituisce una lista vuota `{}`.
- **Nessuna parola chiave `from`**: `lseq` prende `start` direttamente come primo argomento (`lseq 1 to 5`, non `lseq from 1 to 5`).
- **Arrotondamento in virgola mobile**: come in tutta l'aritmetica in virgola mobile IEEE 754, i passi frazionari possono accumulare piccole differenze di arrotondamento. Quando servono valori decimali esatti, preferisci un `lseq` di interi riscalato dentro `lmap`.
