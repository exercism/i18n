# Istruzioni

Il tuo amico Linus è un macchinista che guida treni merci tra le città.
Anche se è bravissimo con i treni, non è altrettanto bravo con la logistica o con i computer.
Vorrebbe il tuo aiuto con la programmazione per organizzare i dettagli dei treni e correggere gli errori nei dati dei percorsi.

~~~~exercism/note
Questo esercizio si potrebbe risolvere facilmente con lo slicing, l'indicizzazione e vari metodi dei `dict`.
Tuttavia, vorremmo che ti esercitassi con il packing, l'unpacking e l'assegnazione multipla nel risolvere ciascuno dei compiti qui sotto.
~~~~

## 1. Crea un array con tutti i vagoni

Il tuo amico tiene traccia da tempo dell'identificativo (ID) di ogni vagone, ma non è mai sicuro di quanti vagoni il sistema dovrà elaborare in un dato momento.
Sarebbe molto più semplice, per il resto del programma di logistica, avere questi dati raggruppati in un unico `list`.

Implementa una funzione `get_list_of_wagons()` che accetta un numero arbitrario di ID di vagoni.
Ogni ID sarà un numero intero positivo.
La funzione deve poi `return` gli ID ricevuti sotto forma di un unico `list`.

```python
>>> get_list_of_wagons(1, 7, 12, 3, 14, 8, 5)
[1, 7, 12, 3, 14, 8, 5]
```

## 2. Correggi l'array dei vagoni

A questo punto, stai iniziando a prendere confidenza con i dati e con il modo in cui vengono usati nel programma di logistica.
Il sistema degli ID assegna sempre alla locomotiva un ID pari a **1**, mentre agli altri vagoni del treno viene assegnato un ID scelto a caso maggiore di **1**.

Il tuo amico ha dovuto agganciare due nuovi vagoni al treno e si è dimenticato di aggiornare il sistema!
In questo momento, la locomotiva (ID 1) si trova nella _terza_ posizione della `list`.
I due nuovi vagoni devono essere spostati alla fine della `list`, altrimenti tutto andrà fuori ordine.

Per complicare ulteriormente le cose, il tuo amico ha appena scoperto una seconda `list` che sembra contenere gli ID dei vagoni mancanti.
Tutto ciò che ricorda è che, una volta spostati i nuovi vagoni, gli ID di questa seconda `list` devono essere posizionati subito dopo la locomotiva designata.

Linus ti sarebbe davvero grato se correggessi i suoi errori e consolidassi i dati.

Implementa una funzione `fix_list_of_wagons()` che accetta due `lists` contenenti gli ID dei vagoni.
Deve spostare i primi due elementi della prima `list` alla fine e inserire i valori della seconda `list` dietro (_alla destra di_) l'ID della locomotiva (**1**).
La funzione deve poi `return` un `list` con le modifiche.

```python
>>> fix_list_of_wagons([2, 5, 1, 7, 4, 12, 6, 3, 13], [3, 17, 6, 15])
[1, 3, 17, 6, 15, 7, 4, 12, 6, 3, 13, 2, 5]
```

## 3. Aggiungi le fermate mancanti

Ora che tutti i dati dei vagoni sono corretti, Linus vorrebbe che aggiornassi le informazioni di instradamento del sistema.
Lungo un percorso di trasporto, un treno può fermarsi in alcune stazioni diverse per caricare e/o scaricare merci.
Ogni viaggio può avere un numero diverso di questi punti di consegna intermedi.
Il tuo amico vorrebbe che aggiornassi il `dict` di instradamento del sistema con le informazioni di consegna mancanti o aggiuntive.

Implementa una funzione `add_missing_stops()` che accetta un `dict` di instradamento seguito da un numero variabile di argomenti keyword.
Questi argomenti possono essere sotto forma di un `dict` che contiene una o più fermate, oppure un numero qualsiasi di coppie `stop_number=city`.
La funzione deve poi restituire il `dict` di instradamento aggiornato con una `key` aggiuntiva che contiene un `list` con tutte le fermate aggiunte, in ordine.

```python
>>> add_missing_stops({"from": "New York", "to": "Miami"},
                      stop_1="Washington, DC", stop_2="Charlotte", stop_3="Atlanta",
                      stop_4="Jacksonville", stop_5="Orlando")

{"from": "New York", "to": "Miami", "stops": ["Washington, DC", "Charlotte", "Atlanta", "Jacksonville", "Orlando"]}
```

## 4. Estendi le informazioni di instradamento

Linus ha lavorato al programma di instradamento e ha notato che ad alcuni percorsi mancano dettagli importanti.
Le informazioni iniziali sul percorso sono state costruite come un `dict` e il tuo amico vorrebbe che aggiornassi quel `dict` con tutto ciò che potrebbe mancare.
Ogni percorso nel sistema richiede dettagli leggermente diversi, quindi Linus preferirebbe davvero una soluzione generica.

Implementa una funzione chiamata `extend_route_information()` che accetta due `dicts`.
Il primo `dict` contiene le città di partenza e di destinazione tra cui si svolge il percorso del treno.

Il secondo `dict` contiene altri dettagli di instradamento, come la velocità, la lunghezza o la temperatura del treno.
La funzione deve restituire un `dict` consolidato con tutte le informazioni di instradamento.

~~~~exercism/note
Il secondo `dict` può contenere proprietà diverse o in numero maggiore rispetto a quelle mostrate nell'esempio.
~~~~

```python
>>> extend_route_information({"from": "Berlin", "to": "Hamburg"}, {"length": "100", "speed": "50"})
{"from": "Berlin", "to": "Hamburg", "length": "100", "speed": "50"}
```

## 5. Correggi il deposito dei vagoni

Quando Linus stava ispezionando il deposito dei vagoni, si è accorto che i vagoni non venivano immagazzinati nell'ordine corretto.
Oltre a un ID, ogni vagone ha un colore che corrisponde al tipo di merce che trasporta.
I vagoni vengono immagazzinati nel deposito in griglie, dove ogni colonna della griglia contiene vagoni dello stesso colore.

Tuttavia, il sistema di logistica mostra che le `lists` di vagoni da immagazzinare nel deposito hanno le _righe_ raggruppate per colore.
Ma perché la griglia di stoccaggio funzioni correttamente, ogni _riga_ deve avere tre colori diversi, così che le _colonne_ si allineino per colore.
Il tuo amico vorrebbe che sistemassi le `lists` del deposito dei vagoni, così che i vagoni vengano immagazzinati correttamente.

Implementa una funzione chiamata `fix_wagon_depot()` che accetta un `list` di tre elementi.
Ogni elemento del `list` è una sottolista (o «riga») che contiene tre `tuples`.
Ogni `tuple` è una coppia `(<wagon ID>, <wagon color>)`.

La funzione deve restituire un `list` con le tre `lists` «riga» riordinate in modo che i vagoni vengano scambiati nelle posizioni corrette.

```python
>>> fix_wagon_depot([
                    [(2, "red"), (4, "red"), (8, "red")],
                    [(5, "blue"), (9, "blue"), (13,"blue")],
                    [(3, "orange"), (7, "orange"), (11, "orange")],
                    ])

[
[(2, "red"), (5, "blue"), (3, "orange")],
[(4, "red"), (9, "blue"), (7, "orange")],
[(8, "red"), (13,"blue"), (11, "orange")]
]
```
