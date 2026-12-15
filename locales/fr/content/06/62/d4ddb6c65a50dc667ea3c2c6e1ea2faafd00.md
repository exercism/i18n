# Indices

## Généralités

- Il n'y a pas de `new` dans une classe immuable. `create` commence par une variable de type `SAME`, qui existe déjà, comme le fait le `create` de l'introduction.
- La routine d'attribut qui prend une valeur ne modifie pas la variable sur laquelle elle est appelée. Elle renvoie un nouveau relèvement, c'est pourquoi c'est ce qui est renvoyé.

## 1. Prends un relèvement

- `%` ramène un nombre dans l'intervalle, mais `-10 % 360` vaut `350` seulement parce que le `%` de Sather ne renvoie jamais de résultat négatif pour un membre de droite positif. Ainsi, un seul `%` suffit, sans cas particulier pour les nombres négatifs.
- La postcondition se place entre le type de retour et le `is`, et `result` est le relèvement renvoyé. On peut en lire les degrés comme pour n'importe quel attribut.

## 2. Tourne

- Ajoute la rotation aux degrés et crée un nouveau relèvement à partir du total avec `#`.
- `create` ramène déjà la réponse dans l'intervalle, donc il n'y a rien à faire pour un virage qui dépasse le nord.

## 3. Compare

- Une seule ligne : compare les deux `degrees`.
- Le type de l'argument est `SAME`, et on lit son attribut de la manière habituelle, avec un point.

## 4. Nomme le point

- L'astuce consiste à décaler d'un demi-segment avant de diviser par la taille d'un segment, pour que ce soit le *centre* de chaque point qui serve de référence pour la mesure. Ensuite, un `%` par le nombre de points replie le haut de l'intervalle sur le nord, ce qui donne 0 pour le nord, 1 pour le nord-est, et ainsi de suite.
- Ensuite, un `case` sur ce nombre, avec les huit noms, et un `else`, dont `case` a toujours besoin même lorsque les huit branches couvrent toutes les valeurs possibles.

## 5. Écris-le

- `+` assemble les morceaux, mais on ne peut ajouter des choses qu'à une _string_. Le nombre vient en premier ici, il a donc besoin de `.str` pour amorcer l'assemblage. `"a" + 1` fonctionne ; `1 + "a"` ne compile pas.
- Appelle `point` plutôt que de recalculer le nom.
