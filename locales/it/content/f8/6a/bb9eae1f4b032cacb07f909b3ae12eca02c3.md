# Suggerimenti

## In generale

- Carica i moduli con `List = require 'pl.List'`, `Set = require 'pl.Set'` e `tablex = require 'pl.tablex'`.
- Consulta la [documentazione di Penlight][penlight-docs].

## 1. Scrivi il titolo

- `List` crea una lista che ha i metodi `slice`, `map` e `join`.
- `slice` prende la prima e l'ultima posizione, ed entrambe sono incluse.
- `map` può usare una funzione che riceve il nome di un articolo.

## 2. Trova gli articoli che puoi permetterti

- `filter` mantiene gli articoli per cui una funzione restituisce vero, e `map` ne ricava i nomi.
- La funzione che passi a `filter` può usare il parametro `limit` della funzione.

## 3. Somma i prezzi

- Usa `map` per creare una lista di prezzi e `reduce` per sommarli.
- Controlla cosa restituisce `reduce` per una lista vuota.

## 4. Trova i tag in comune

- `Set` crea un insieme a partire da una lista.
- Uno degli operatori degli insiemi dà i valori presenti in entrambi.

## 5. Raccogli tutti i tag

- Crea un insieme per ogni articolo, e poi combinali.
- Uno degli operatori degli insiemi dà i valori che stanno in un insieme o nell'altro, e `reduce` può combinare gli insiemi.
- Controlla cosa restituisce `reduce` per una lista vuota.

## 6. Controlla i tag richiesti

- Crea un insieme con i tag cercati e un insieme con i tag dell'articolo.
- Uno degli operatori degli insiemi dice se tutti i valori del primo insieme sono nel secondo.
- Racchiudi gli insiemi tra parentesi, come in `Set(wanted)`, quando la chiamata è seguita da un operatore.

## 7. Crea uno snapshot

- `tablex.copy` copia solo il primo livello, e le tabelle interne sarebbero ancora condivise.
- `tablex` ha una funzione che copia anche le tabelle interne.

## 8. Trova i campi modificati

- Pensa a un modo per ottenere i nomi dei campi di entrambe le tabelle, compresi i campi aggiunti o rimossi.
- `tablex.keys` dà le chiavi di una tabella come `List`.
- `tablex.deepcompare` confronta due valori in base al loro contenuto, comprese le tabelle interne.
- Una `List` ha i metodi `filter` e `sort`, e `sort` restituisce la lista.

## 9. Compila i valori predefiniti

- `tablex.merge` dà una nuova tabella e non modifica le due tabelle.
- Pensa a quale delle due tabelle deve venire per ultima.
- Senza `true` come ultimo argomento, `tablex.merge` dà solo i campi presenti in entrambe le tabelle.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
