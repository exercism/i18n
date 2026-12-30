# Istruzioni

Elyse è pronta a giocare a qualche gioco di carte con i suoi amici.
Le servono alcune operazioni ausiliarie per formattare le mani, distribuire porzioni di carte da un mazzo, visualizzare in anteprima carte bonus, pescare carte nella sua mano e dividere una stringa in una mano di carte.

Hai sei attività, una per ciascuna operazione.
Non stampare nulla oltre all'output richiesto.

Questo programma usa un'_interfaccia a sottocomandi_.
Il primo argomento indica l'operazione da eseguire, mentre gli argomenti successivi sono gli input di quell'operazione.
Il codice iniziale in `card_games.sh` si occupa già per te della diramazione tramite `case` e dell'estrazione degli argomenti.

## 1. Formattare una mano come stringa separata

Dato un separatore sotto forma di stringa e un array di carte, stampa tutte le carte su una sola riga, unite dal primo carattere del separatore.
Se la mano è vuota, stampa una riga vuota.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Distribuire una porzione di carte da un mazzo

Dato un `offset` iniziale (contando da 0), un `count` e un array di carte nel mazzo, stampa `count` carte a partire da `offset`, separate da spazi su una sola riga.
Se restano meno di `count` carte, stampa tutte quelle che rimangono.
Se `count` è `0`, stampa una riga vuota.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Prendere il resto del mazzo

Dato un `offset` iniziale (contando da 0) e un array di carte nel mazzo, stampa tutte le carte da `offset` alla fine del mazzo, separate da spazi su una sola riga.
Se `offset` è oltre la fine del mazzo, stampa una riga vuota.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Visualizzare in anteprima una carta bonus senza modificare la mano

Data una carta `bonus` e un array di carte in `hand`, completa la funzione `preview_with_bonus` in modo che riceva la carta bonus e gli elementi di `hand` per valore, aggiunga la carta bonus alla propria copia locale e stampi la mano visualizzata in anteprima su una sola riga, con le carte separate da spazi.
Poi, tornando nel ramo `preview_bonus`, stampa la `hand` originale allo stesso modo su una seconda riga per confermare che non è stata modificata (se `hand` era vuota, la seconda riga è vuota).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Pescare una carta nella mano sul posto

Dato un `new_card` e un array di carte in `hand`, completa la funzione `draw_in_place`.
`draw_in_place` riceve il **nome** dell'array `hand` e `new_card`.
Aggiunge `new_card` all'array del chiamante usando un nameref.
Poi lascia che il ramo `draw_card` stampi la `hand` aggiornata su una sola riga, con le carte separate da spazi.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Dividere una stringa in una mano di carte

L'amico di Elyse invia una mano di carte sotto forma di un'unica stringa.
Dato un carattere separatore e quella stringa, dividi la stringa in un array `hand`, poi stampa ogni carta su una riga a sé.
Se la stringa è vuota, stampa una riga vuota.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
