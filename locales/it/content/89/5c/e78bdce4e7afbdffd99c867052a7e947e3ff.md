# Introduzione

## Array associativi

Gli array associativi usano stringhe come indici, non numeri.
Tutto ciò che è descritto nel concetto [Array][arrays] vale anche per gli array associativi, ma con alcune piccole differenze.
In genere usiamo il termine «chiave», non «indice»: gli array associativi associano chiavi a valori.

### Dichiarare un array associativo

A differenza degli array, gli array associativi **devono** essere dichiarati.
Usa l'opzione `-A` di `declare` (o di `local` all'interno di una funzione):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Inizializzare un array associativo

Le coppie chiave-valore si specificano all'interno dell'elenco tra parentesi:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

L'output è:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Tieni presente che gli array associativi **non sono ordinati**.
~~~~

La dichiarazione e l'inizializzazione possono avvenire in una sola riga.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

Nelle versioni recenti di Bash, l'inizializzazione può usare un elenco `(key value key value ...)`.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Questa sintassi `(key value ...)` richiede parole separate nell'assegnazione composta, quindi espandere direttamente un altro array **non** funziona come previsto in Bash 5.3+:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Invece di dividere `"${kv[@]}"` in chiavi e valori alternati, Bash tratta l'intera espansione come un'unica chiave con un valore vuoto (e fallisce con `bad array subscript` se `kv` è vuoto).
Per popolare un array associativo a partire da un array indicizzato, scorri i suoi indici due alla volta e assegna esplicitamente ogni coppia.
~~~~

### Accedere ai valori

Per accedere agli elementi si usa la stessa sintassi degli array indicizzati numericamente: `${mymap[$key]}`.

Le chiavi degli array associativi non vengono valutate in un contesto aritmetico.
Serve la solita sintassi di espansione dei parametri (il `$`).

### Verificare se una chiave esiste

Usa il test `-v`, come per gli [array indicizzati numericamente][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

In questo modo si distingue una chiave mancante da una chiave il cui valore è una stringa vuota.

### Assegnare a un array associativo

L'assegnazione usa la stessa sintassi degli array indicizzati numericamente:

```bash
mymap[$key]="$value"
```

### Rimuovere una chiave

Usa il comando `unset`, come hai visto nel concetto [Array][arrays].

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
Gli apici singoli impediscono alla _shell_ di espandere `$key`, quindi `unset` riceve il testo letterale `mymap[$key]`.
Il comando `unset` stesso espande poi `$key` quando determina quale elemento rimuovere.
Questo mantiene intatta anche una chiave che contiene spazi o caratteri glob.
~~~~

### Contare le chiavi

Il numero di coppie chiave-valore si ottiene con la stessa sintassi della lunghezza di un array:

```bash
echo "${#mymap[@]}"
```

### Iterare

Puoi usare un ciclo `for value in "${mymap[@]}"` per iterare.
Di solito, però, vuoi avere anche la chiave insieme al valore.

Usa la sintassi `"${!mymap[@]}"` che abbiamo visto nel concetto [Array][arrays].

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

L'output è

```
second -> bar
first -> foo
third -> baz
```

Ricorda: le chiavi non hanno un ordine.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
