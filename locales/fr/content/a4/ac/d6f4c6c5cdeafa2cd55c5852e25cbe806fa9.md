# Indices

## Général

- Chaque tâche compare une valeur à une liste fixe, et c'est exactement à ça que sert `case`.
- Chaque `case` a besoin d'un `else`, même quand les branches au-dessus semblent complètes.
  Sans cela, une valeur qui ne correspond à rien arrête le programme.

## 1. Le tarif d'une zone

- Trois branches `when` et un `else`.
  Le `else` couvre tous les nombres qui ne sont pas une zone.
- La zone 0 et une zone inconnue ne coûtent rien toutes les deux, mais ce sont des cas différents ; les écrire sous forme de branches séparées dit bien ce que l'on veut dire.

## 2. Quel type de ticket ?

- Deux de ces lettres donnent la même réponse, elles partagent donc une seule branche, séparées par une virgule.
- Guillemets simples : l'argument est un `CHAR`, et non un `STR`.

## 3. Quel type de jour ?

- Deux branches, l'une listant deux jours et l'autre cinq.
- Une _string_ se compare avec `=` de la même façon qu'un nombre, donc elle fonctionne dans un `case` sans modification.

## 4. Le plafond journalier

- Tu as déjà une routine qui transforme un jour en type de jour.
  Appelle-la, puis fais un `case` sur la réponse.
- En faisant ainsi, la liste des jours n'est écrite qu'une seule fois.
  La répéter ici est précisément l'erreur que cette tâche est conçue pour débusquer.
