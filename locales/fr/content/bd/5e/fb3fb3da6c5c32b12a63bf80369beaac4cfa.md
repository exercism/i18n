# Instructions

Tu as soudain une envie irrésistible de *pancakes*.
En personne moderne et à l'aise avec la technique, tu décides d'écrire un script bash qui affiche ta liste de courses.

La liste de courses complète est stockée dans un fichier.
Passe le nom du fichier au script comme premier argument de ligne de commande.
Le code de départ stocke déjà cet argument dans la variable `shopping_list_file` ; on verra les variables plus tard.
Chaque tâche complète le même script, alors conserve la sortie des tâches précédentes.
N'affiche rien d'autre que la sortie demandée.

Exécute le script avec :

```bash
bash shopping.sh shopping-list.txt
```

## 1. Affiche le nom de la liste de courses

Utilise `head`, `awk` ou `sed` (ou tout autre outil que tu connais) pour n'afficher que la première ligne de `"$shopping_list_file"`.
Lis le nom directement dans le fichier au lieu d'afficher un nom « en dur » (une valeur fixe écrite dans le script) avec `echo`.
Tu n'as pas besoin d'apprendre ces outils en profondeur pour cet exercice : les indices fournissent les commandes adaptées.

Avec le fichier fourni, la sortie doit être :

```text
Ingredients for pancakes
```

## 2. Compte les ingrédients

Avant de partir, tu te demandes combien d'articles figurent sur cette liste de courses.
Tu n'as pas besoin d'un compte exact des ingrédients : le nombre total de lignes du fichier est une approximation suffisante.

Utilise `wc` pour compter les lignes de `"$shopping_list_file"`.
Affiche une ligne vide après le nom de la liste de courses et avant ce décompte.

Avec le fichier fourni, cette tâche ajoute la sortie suivante après cette ligne vide :

```text
21 shopping-list.txt
```

## 3. Affiche la substitution du babeurre

Tu arrives au magasin et tu découvres qu'il n'y a plus de babeurre.
Heureusement, la section des substitutions indique que tu peux utiliser du lait ordinaire.

Après le décompte des lignes, affiche une ligne vide.
Puis utilise `echo` pour afficher la phrase suivante :

```text
The substitution for buttermilk is    regular milk
```

Les quatre espaces entre `is` et `regular milk` sont intentionnels.
Ta sortie doit correspondre exactement.
