# Instructions

En tant que future magicienne, Elyse a besoin de s'entraîner sur quelques bases.
Elle a une pile de cartes qu'elle veut manipuler.

Pour simplifier un peu les choses, elle n'utilise que les cartes de 1 à 10, si bien que sa pile de cartes peut être représentée par un vecteur de nombres.
La position d'une carte est son indice dans le vecteur : la position 0 est le *bas* de la pile, et la dernière position est le *haut*.

## 1. Récupère une carte de la pile

Pour récupérer une carte, définis la procédure `get-card`, qui prend une pile et une position.
Elle renvoie la carte à cette position.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Échange une carte dans la pile

Fais un tour de passe-passe : définis la procédure `set-card!`, qui prend une pile, une position et une carte de remplacement.
Elle modifie la pile en plaçant la carte de remplacement à cette position.
Sa valeur de retour n'a pas d'importance.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Fais apparaître une pile de cartes

Fais apparaître des cartes comme par magie : définis la procédure `make-stack`, qui prend une carte et un nombre.
Elle renvoie une nouvelle pile contenant ce nombre de copies de la carte.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Enchante la pile

Le sort préféré d'Elyse double la valeur de chaque carte.
Définis la procédure `enchant`, qui prend une pile.
Elle renvoie une nouvelle pile où chaque carte est doublée, et laisse la pile d'origine inchangée.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Intervertis les cartes du haut et du bas

Définis la procédure `swap-top-and-bottom!`, qui prend une pile contenant au moins une carte.
Elle modifie la pile en intervertissant ses cartes du haut et du bas, et laisse les autres à leur place.
Sa valeur de retour n'a pas d'importance.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Trouve une carte

Définis la procédure `find-card`, qui prend une pile et une carte.
Elle renvoie la position de la carte, ou `#f` si la carte n'est pas dans la pile.
Si la carte apparaît plusieurs fois, elle renvoie la plus petite position.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Fais la somme de la pile

Définis la procédure `stack-total`, qui prend une pile.
Elle renvoie la somme de toutes les cartes de la pile, ou 0 pour une pile vide.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
