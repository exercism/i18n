# Indices

## Général

- Lis la documentation sur les [pipelines][pipelines] et les [listes de commandes][lists] dans le manuel de bash.
- Chaque commande d'un pipeline lit la sortie de la commande qui la précède.
- Les commandes `grep`, `cut`, `sort`, `uniq`, `head` et `tail` font chacune un petit travail.
  Lis leur page de manuel pour trouver les options dont tu as besoin.
- Essaie chaque pipeline une commande à la fois.
  N'ajoute la commande suivante que lorsque la sortie obtenue jusqu'ici semble correcte.

## 1. Affiche les sources des erreurs

- Garde uniquement les lignes dont le niveau est `ERROR`.
- Utilise `cut` pour sélectionner un champ, et indique-lui quel caractère sépare les champs.
- `sort` dispose d'une option pour supprimer les lignes en double.

## 2. Trouve le niveau le plus fréquent

- Commence par sélectionner le niveau de chaque entrée.
- `uniq` ne compare que les lignes qui se suivent, donc trie d'abord les lignes.
- `uniq` peut afficher le nombre de lignes qu'il regroupe.
  Le compte se retrouve alors devant chaque ligne, après quelques espaces.
- Trie à nouveau les lignes comptées, cette fois par nombre, pour que le compte le plus élevé arrive en premier.
- `head` prend des lignes au début de son entrée.
- Supprime le compte de la sortie.
  `tr` peut réduire les espaces répétés à un seul, puis `cut` peut sélectionner un champ.

## 3. Montre les erreurs récentes

- Commence avec le même `grep` que dans la première tâche.
- `tail` prend des lignes à la fin de son entrée, et son option prend le nombre de lignes à prendre.
- Pour afficher la source et le message, `cut` peut sélectionner une plage de champs : un nombre suivi d'un tiret sélectionne ce champ et tous les champs qui le suivent.

## 4. Donne l'alerte

- `grep` a une option qui l'empêche d'afficher quoi que ce soit.
  Son code de sortie permet de savoir s'il a trouvé quelque chose.
- L'opérateur `&&` n'exécute la commande suivante que si la précédente a réussi.
- Le code de sortie d'une liste de commandes est celui de la dernière commande exécutée.
  Si `grep` ne trouve rien, son code de sortie n'est pas zéro.

## 5. Vérifie le fichier de journal

- Utilise le même `grep` silencieux que dans la tâche précédente, avec une option qui permet à un seul motif de correspondre à l'un ou l'autre des mots.
- L'opérateur `||` n'exécute la commande suivante que si la précédente a échoué.
- La commande `exit` met fin au script.
  Elle prend un argument facultatif qui définit son code de sortie, et vaut par défaut le code de sortie précédent.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
