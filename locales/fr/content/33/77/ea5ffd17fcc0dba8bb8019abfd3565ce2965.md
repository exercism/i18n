# Consignes

Un nouveau club de poésie a ouvert en ville, et tu envisages d'y aller.
Comme il y a déjà eu des incidents par le passé, le club applique une politique d'entrée très particulière qu'il te faudra maîtriser avant de tenter d'entrer.

Le club de poésie a deux portes, une porte de devant et une porte de derrière, et toutes les deux sont gardées.
Pour entrer, il te faudra trouver le mot de passe du jour.

Le mot de passe repose toujours sur un poème et s'obtient en deux étapes :

1. Le garde récite le poème, vers par vers, et tu dois répondre par une lettre bien précise de ce vers.
2. Le garde t'annonce ensuite d'un coup toutes les lettres que tu as données, et tu dois les écrire sur un bout de papier dans un format précis.

Les détails de ce processus dépendent de la porte par laquelle tu cherches à entrer.

## 1. Récupère la première lettre d'une phrase

Pour déterminer les lettres du mot de passe de la porte de devant, tu dois répondre par la première lettre de chaque vers du poème que le garde te récite.

Pour obtenir un joli mot de passe, les membres du club de poésie aiment utiliser des poèmes **acrostiches**.
Cela signifie que la première lettre de chaque phrase forme un mot.
Voici un exemple de l'un de leurs auteurs préférés, Michael Lockwood :

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quand le garde récite `Stands so high`, tu réponds `S`.
Quand le garde récite `Huge hooves too`, tu réponds `H`.

Définis la procédure `frontDoorResponse` qui prend un vers du poème en argument et renvoie le premier caractère de ce vers.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Mets une majuscule à un mot

Maintenant que tu as toutes les bonnes lettres, il ne te reste plus qu'à mettre correctement la majuscule au mot pour obtenir le mot de passe de la porte de devant.

Définis la procédure `frontDoorPassword` qui accepte une _string_ (les lettres réunies à la tâche 1) et la renvoie avec les majuscules correctes : le premier caractère en majuscule et tous les autres en minuscule.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Récupère la dernière lettre d'une phrase

Pour déterminer les lettres du mot de passe de la porte de derrière, tu dois répondre par la dernière lettre de chaque vers du poème que le garde te récite.

Les membres du club de poésie sont vraiment malins.
Le poème mentionné plus haut est aussi un **télestiché**, ce qui signifie que la dernière lettre de chaque phrase forme elle aussi un mot :

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quand le garde récite `Stands so high`, tu réponds `h`.
Quand le garde récite `Huge hooves too`, tu réponds `o`.

Note que le garde fait parfois des pauses stylistiques (sous forme d'espaces) au début ou à la fin d'un vers.
Il te faudra ignorer ces pauses pour trouver la bonne lettre.

Définis la procédure `backDoorResponse` qui prend un vers du poème en argument et renvoie le dernier caractère non blanc de ce vers.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Sois poli

Pour entrer dans le club de poésie par la porte de derrière, il faut être particulièrement poli.
Donc, cette fois, pour obtenir le mot de passe, tu dois mettre correctement la majuscule au mot et ajouter `", please"` à la fin.

Définis la procédure `backDoorPassword` qui accepte une _string_ (les lettres réunies à la tâche 3) et renvoie la version polie du mot de passe avec sa majuscule.

```tcl
backDoorPassword "horse"
# => Horse, please
```
