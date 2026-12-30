# Introduzione

## Espansione dei parametri

L'_espansione dei parametri_ è ciò che accade quando bash sostituisce `$name` con un valore.
Scritta con le parentesi graffe, `${name...}`, può anche trasformare il valore nel momento in cui viene prodotto.

Immagina di avere una variabile che contiene un nome di file, come `/home/alice/report.txt`, e di volere solo il nome di base, `report.txt`.
Oppure magari vuoi sostituire `.txt` con `.bak` per creare un backup.
Magari vuoi usare un valore predefinito quando a uno script non viene passato alcun argomento.
Potresti usare un altro programma per modificare la stringa, ma bash può fare tutto questo da solo come parte dell'espansione dei parametri.

Alcune di queste potrebbero sembrarti familiari dalla sezione [Variabili][variables].

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

La maggior parte delle espansioni dei parametri lascia la variabile stessa intatta.
Influiscono solo su ciò che l'espansione produce.
Per conservare il risultato, assegnalo a una variabile.

La maggior parte di queste forme funziona anche sui parametri posizionali, come `${1%.txt}`.

### Lunghezza

`${#name}` è il numero di caratteri nel valore.
È diverso da `$#`, il numero di argomenti.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
Ciò che conta come carattere dipende dalla _locale_ in uso, cioè dalle impostazioni della lingua del sistema.
In una locale UTF-8, `é` è un carattere.
Nella locale `C`, bash conta i byte, e `é` ne occupa due.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Alcuni simboli che sembrano un solo carattere, come un'emoji di bandiera, sono in realtà più caratteri uniti insieme, e ognuno viene contato.
L'espansione di sottostringhe conta allo stesso modo.
~~~~

### Sottostringhe

`${name:offset:length}` prende `length` caratteri dal valore memorizzato in `name`, a partire dalla posizione `offset`.
Il primo carattere si trova in posizione 0.
Se ometti la lunghezza, ottieni tutto fino alla fine.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Un offset negativo conta dalla fine del valore.
Che l'offset sia positivo o negativo, se va oltre il valore, il risultato è vuoto.
Metti uno spazio prima del segno meno, perché `:-` significa un'altra cosa, come vedremo più avanti.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Rimuovere un prefisso o un suffisso

Queste espansioni rimuovono dall'estremità del valore il testo che corrisponde a un pattern.
I pattern sono i pattern glob che hai incontrato in [Espansione dei nomi di file][glob] e che hai usato in [Condizionali][conditionals]: `*`, `?` e `[...]`.
Qui corrispondono al valore, non ai nomi di file.

| Espansione          | Rimuove                         |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | la corrispondenza più corta all'inizio |
| `${name##pattern}` | la corrispondenza più lunga all'inizio  |
| `${name%pattern}`  | la corrispondenza più corta alla fine   |
| `${name%%pattern}` | la corrispondenza più lunga alla fine    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Per ricordare quale è quale: su una tastiera statunitense `#` si trova a sinistra di `%`, e `#` agisce sull'estremità sinistra del valore.
Un simbolo raddoppiato rimuove di più.

Il pattern deve corrispondere proprio all'inizio (o proprio alla fine) del valore.
Se non corrisponde, non viene rimosso nulla.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Puoi usarle per ricavare la directory o l'estensione da un percorso.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Se il valore non contiene `/` o non contiene `.`, il pattern non corrisponde e ottieni l'intero valore.

Un uso comune è dividere un valore in corrispondenza di un separatore.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Non servono virgolette a destra di un'assegnazione: bash non divide il valore in parole in quel punto.
Se il valore non contiene `=`, non viene rimosso nulla, e sia `key` sia `value` ricevono l'intera stringa.

### Ricerca e sostituzione

`${name/pattern/replacement}` sostituisce la prima corrispondenza del pattern.
`${name//pattern/replacement}` sostituisce ogni corrispondenza.
La ricerca e sostituzione è _avida_: ogni corrispondenza è la più lunga possibile.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Senza una sostituzione, le corrispondenze vengono rimosse.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Inizia il pattern con `#` per corrispondere solo all'inizio del valore, oppure con `%` per corrispondere solo alla fine.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Per far corrispondere una `/`, metti una barra rovesciata prima.
Una barra rovesciata fa anche corrispondere letteralmente `*` o `?`.
Nella ricerca e sostituzione, scrivi `\#` o `\%` per far corrispondere una `#` o una `%` letterali all'inizio di un pattern.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
In bash 5.2 e versioni successive, `&` nella sostituzione rappresenta il testo corrispondente, anche quando l'intera espansione è tra virgolette doppie.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Per ottenere una `&` semplice, metti una barra rovesciata prima.
I consigli e gli esempi in questa nota valgono per bash 5.2 e versioni successive: le versioni più vecchie possono mantenere la barra rovesciata o le virgolette nel risultato.

Questo vale anche per una `&` che proviene da una variabile.
Metti tra virgolette quella variabile per usarne il valore così com'è.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Virgolette e pattern

Metti virgolette doppie attorno all'intera espansione, come faresti per una variabile semplice.
Il pattern all'interno funziona comunque come pattern.

Se il pattern proviene da una variabile, `*`, `?` e `[...]` nel valore della variabile agiscono come caratteri jolly.
Metti tra virgolette quella variabile per far corrispondere il suo valore letteralmente.
In questo esempio, `***` senza virgolette corrisponde a qualsiasi testo, quindi l'intera riga viene rimossa.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Valori predefiniti

Queste espansioni gestiscono una variabile che potrebbe non avere un valore.
Una variabile è _non impostata_ se non le è mai stato dato un valore, ed è _vuota_ se il suo valore è la stringa vuota, come in `name=""`.

| Espansione          | Se `name` non è impostata o è vuota                       |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | si espande in `word`                                 |
| `${name:=word}`    | assegna `word` a `name`, poi si espande in quel valore |
| `${name:?message}` | stampa `message` come errore e interrompe lo script |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=` non può assegnare ai parametri posizionali, quindi usa `:-` con quelli.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Con `:?`, uno script a cui manca un valore si interrompe con un errore.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

Quel `1` subito prima del messaggio è il nome del parametro.
Il nome dello script e il numero di riga dipendono dallo script.

Esiste anche `${name:+word}`, che funziona al contrario: si espande in `word` solo se `name` ha un valore.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Ognuna di queste può essere scritta senza i due punti: `${name-word}`, `${name=word}`, `${name?message}` e `${name+word}`.
In quel caso, un valore vuoto conta come valore, e solo una variabile non impostata viene considerata mancante.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Cambiare maiuscole e minuscole

`^^` converte un valore in maiuscolo, e `,,` lo converte in minuscolo.
Un singolo `^` o una singola `,` cambia solo il primo carattere.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

Per cambiare maiuscole e minuscole serve bash versione 4.0 o successiva.
Il bash fornito con macOS è più vecchio.

### Un'espansione alla volta

Non puoi applicare una di queste forme al risultato di un'altra: qualcosa come `${${path##*/}%.*}` è un errore.
Per fare due cose a un valore, usa due passaggi.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

Il manuale di bash descrive queste e altre ancora in [Espansione dei parametri della shell][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
