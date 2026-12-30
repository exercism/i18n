# Instructions

Elyse est prête à jouer à quelques jeux de cartes avec ses amis.
Elle a besoin de quelques opérations utilitaires pour mettre en forme des mains, distribuer des portions d'un paquet, prévisualiser des cartes bonus, piocher des cartes dans sa main et découper une _string_ en une main de cartes.

Tu as six tâches, une pour chaque opération.
N'affiche rien d'autre que la sortie demandée.

Ce programme utilise une _interface de sous-commandes_.
Le premier argument nomme l'opération à effectuer, et les arguments restants sont les entrées propres à cette opération.
Le code de départ dans `card_games.sh` gère déjà la sélection par `case` et l'extraction des arguments à ta place.

## 1. Formate une main en une _string_ séparée

Étant donné une _string_ de séparation et un tableau de cartes, affiche toutes les cartes sur une seule ligne, jointes par le premier caractère du séparateur.
Si la main est vide, affiche une ligne vide.

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. Distribue une portion de cartes depuis un paquet

Étant donné un `offset` de départ (en comptant à partir de 0), un `count` et un tableau de cartes dans le paquet, affiche `count` cartes à partir de `offset`, séparées par des espaces sur une seule ligne.
S'il reste moins de `count` cartes, affiche toutes celles qui restent.
Si `count` vaut `0`, affiche une ligne vide.

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. Prends le reste du paquet

Étant donné un `offset` de départ (en comptant à partir de 0) et un tableau de cartes dans le paquet, affiche toutes les cartes depuis `offset` jusqu'à la fin du paquet, séparées par des espaces sur une seule ligne.
Si `offset` dépasse la fin du paquet, affiche une ligne vide.

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. Prévisualise une carte bonus sans modifier la main

Étant donné une carte `bonus` et un tableau de cartes dans `hand`, complète la fonction `preview_with_bonus` pour qu'elle reçoive la carte bonus et les éléments de `hand` par valeur, ajoute la carte bonus à la fin de sa copie locale et affiche la main prévisualisée sur une seule ligne, en séparant les cartes par des espaces.
Ensuite, de retour dans la branche `preview_bonus`, affiche le tableau `hand` d'origine de la même façon sur une deuxième ligne pour confirmer que le tableau `hand` n'a pas été modifié (si `hand` était vide, la deuxième ligne est vide).

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. Pioche une carte dans la main sur place

Étant donné une carte `new_card` et un tableau de cartes dans `hand`, complète la fonction `draw_in_place`.
`draw_in_place` reçoit le **nom** du tableau `hand` et `new_card`.
Elle ajoute `new_card` à la fin du tableau de l'appelant à l'aide d'une référence de nom.
Ensuite, laisse la branche `draw_card` afficher le tableau `hand` mis à jour sur une seule ligne, en séparant les cartes par des espaces.

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. Découpe une _string_ en une main de cartes

Un ami d'Elyse envoie une main de cartes sous la forme d'une seule _string_.
Étant donné un caractère de séparation et cette _string_, découpe la _string_ en un tableau `hand`, puis affiche chaque carte sur sa propre ligne.
Si la _string_ est vide, affiche une ligne vide.

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
