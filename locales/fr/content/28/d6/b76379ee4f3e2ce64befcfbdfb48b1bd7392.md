# Indices

## Général

- Les positions sont numérotées à partir de 0, donc la carte du dessus d'une pile de longueur `n` est à la position `n - 1`.
- Une procédure dont le nom se termine par `!` modifie la pile qu'on lui donne, et sa valeur de retour n'a pas d'importance.
- La section [Vecteurs][ref-r6rs-vectors] de R6RS décrit toutes les procédures sur les vecteurs.

## 1. Récupère une carte d'une pile

- Une procédure renvoie l'élément situé à un indice.

## 2. Échange une carte dans la pile

- Une procédure modifie l'élément situé à un indice, en place.

## 3. Fais apparaître une pile de cartes

- L'une des procédures qui créent un vecteur prend une longueur et une valeur avec laquelle le remplir.
  Vérifie l'ordre de ses arguments.

## 4. Enchante la pile

- Quelle procédure crée un nouveau vecteur en appelant une procédure sur chaque élément d'un autre vecteur ?

## 5. Échange les cartes du dessus et du dessous

- Une fois que tu as modifié l'une des deux positions, la carte qui s'y trouvait n'est plus là, alors sauvegarde-la d'abord.
- Avec `let` ou `let*`, on peut nommer la position du dessus et la carte sauvegardée.

## 6. Trouve une carte

- Un `let` nommé peut parcourir les positions, en partant de 0.
- La boucle doit pouvoir s'arrêter de deux façons : quand elle trouve la carte, et quand elle a épuisé les positions.
  Vérifie d'abord le cas où elle a épuisé les positions, pour que `vector-ref` ne reçoive jamais une position au-delà de la fin.

## 7. Additionne la pile

- Un vecteur peut être transformé en liste, et le [concept Procédures d'ordre supérieur][concept-higher-order-procedures] a montré des façons d'additionner une liste.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
