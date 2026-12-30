# Anleitung

Elyse möchte mit ihren Freunden ein paar Kartenspiele spielen.
Dafür braucht sie ein paar Hilfsoperationen: Hände formatieren, Teilstücke aus einem Deck austeilen, Bonuskarten in der Vorschau anzeigen, Karten auf ihre Hand ziehen und einen String in eine Hand aus Karten aufteilen.

Du hast sechs Aufgaben, eine für jede Operation.
Gib nichts anderes aus als die verlangte Ausgabe.

Dieses Programm verwendet eine _Schnittstelle mit Unterbefehlen_.
Das erste Argument benennt die auszuführende Operation, und die übrigen Argumente sind die Eingabewerte dieser Operation.
Der Startcode in `card_games.sh` übernimmt bereits die `case`-Verzweigung und das Auslesen der Argumente für dich.

## 1. Eine Hand als getrennten String formatieren

Gegeben sind ein Trenn-String und eine Liste von Karten. Gib alle Karten in einer einzigen Zeile aus, verbunden durch das erste Zeichen des Trenn-Strings.
Wenn die Hand leer ist, gib eine leere Zeile aus.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Ein Teilstück der Karten aus einem Deck austeilen

Gegeben sind ein Startwert `offset` (ab 0 gezählt), eine Anzahl `count` und eine Liste von Karten im Deck. Gib `count` Karten ab `offset` aus, durch Leerzeichen getrennt in einer einzigen Zeile.
Wenn weniger als `count` Karten übrig sind, gib alle übrigen Karten aus.
Wenn `count` `0` ist, gib eine leere Zeile aus.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Den Rest des Decks nehmen

Gegeben sind ein Startwert `offset` (ab 0 gezählt) und eine Liste von Karten im Deck. Gib alle Karten von `offset` bis zum Ende des Decks aus, durch Leerzeichen getrennt in einer einzigen Zeile.
Wenn `offset` hinter dem Ende des Decks liegt, gib eine leere Zeile aus.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Eine Bonuskarte in der Vorschau anzeigen, ohne die Hand zu verändern

Gegeben sind eine Bonuskarte `bonus` und eine Liste von Karten in `hand`. Vervollständige die Funktion `preview_with_bonus` so, dass sie die Bonuskarte und die Elemente von `hand` als Wert erhält, die Bonuskarte an ihre lokale Kopie anhängt und die Vorschau-Hand durch Leerzeichen getrennt in einer einzigen Zeile ausgibt.
Dann, zurück im Zweig `preview_bonus`, gib die ursprüngliche `hand` auf die gleiche Weise in einer zweiten Zeile aus, um zu bestätigen, dass sie nicht verändert wurde (wenn `hand` leer war, ist die zweite Zeile leer).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Eine Karte direkt in die Hand ziehen

Gegeben sind eine neue Karte `new_card` und eine Liste von Karten in `hand`. Vervollständige die Funktion `draw_in_place`.
`draw_in_place` erhält den **Namen** des Arrays `hand` und `new_card`.
Sie hängt `new_card` mithilfe einer Namensreferenz an das Array des Aufrufers an.
Dann soll der Zweig `draw_card` die aktualisierte `hand` durch Leerzeichen getrennt in einer einzigen Zeile ausgeben.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Einen String in eine Hand aus Karten aufteilen

Eine Freundin oder ein Freund von Elyse schickt eine Hand aus Karten als einen einzigen String.
Gegeben sind ein Trennzeichen und dieser String. Teile den String in ein Array `hand` auf und gib dann jede Karte in einer eigenen Zeile aus.
Wenn der String leer ist, gib eine leere Zeile aus.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
