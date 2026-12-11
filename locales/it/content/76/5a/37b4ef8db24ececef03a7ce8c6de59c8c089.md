# Introduzione

## Namespace

Per impostazione predefinita, le procedure e le variabili di primo livello in Tcl vivono nello namespace globale (`::`).
Man mano che i programmi crescono, mettere tutto in `::` rischia di creare collisioni tra nomi.
Gli namespace raggruppano comandi e variabili correlati in scope separati, proprio come i moduli o i pacchetti in altri linguaggi.

### Creare uno namespace (`namespace eval`)

Usa `namespace eval name script` per creare uno namespace (se non esiste già) e valutare `script` al suo interno:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

All'interno di `namespace eval`, `proc` definisce i comandi in quello namespace invece che in `::`.
Al di fuori dello namespace, chiami il comando qualificandone il nome con `::`, come `math::double` o `::math::double`.
Se chiami di nuovo `namespace eval` con lo stesso nome, Tcl riapre lo namespace esistente e vi valuta il nuovo script.

### Variabili di uno namespace (`variable`)

Usa `variable` all'interno di `namespace eval` per dichiarare una variabile con scope limitato allo namespace, e usa `variable` all'interno di un `proc` per collegarti a quella variabile dello namespace:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

All'interno di un `proc`, `variable value` collega il nome locale `value` a `counter::value`, cioè la variabile nello namespace in cui è definita la procedura, non lo namespace di chi la chiama.

### Esportare comandi ed ensemble

Invece di obbligare chi chiama a scrivere `math::double` o `counter::next`, puoi esporre uno namespace come un unico comando con dei sottocomandi (proprio come `string` o `dict`) usando `namespace export` e `namespace ensemble create`:

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

Solo i comandi esportati diventano sottocomandi dell'ensemble `math`; `helper` resta privato allo namespace (`math::helper`).
Puoi elencare più comandi in `namespace export` oppure passare `*` per esportare tutti i comandi dello namespace.

### Importazione e namespace corrente

Puoi anche portare direttamente nello scope corrente i comandi esportati da un altro namespace con `namespace import`:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

All'interno di uno namespace o di una procedura, `namespace current` restituisce il nome completo dello namespace corrente (per esempio, `::math` o `::`).
