# Instructions

Un organisme de recherche a remarqué que certains de ses jeunes chercheurs utilisaient des méthodes peu optimales dans leurs analyses.
L'une de ces méthodes consiste à convertir immédiatement les probabilités en nombres décimaux, avant de faire d'autres calculs.

Les chercheurs expérimentés préfèrent utiliser des fractions exactes dans leurs calculs, qui ne perdent jamais en précision.
Ils aimeraient savoir si les habitudes des jeunes chercheurs ont changé les résultats de leurs études.

Il y avait deux types d'étude : 

- De nombreux tests ont été réalisés, chacun donnant une probabilité de succès, puis la moyenne de ces probabilités a été calculée.
- De nombreux événements indépendants ont été testés, et la probabilité qu'ils se produisent tous a été calculée en multipliant leurs probabilités entre elles.

Les chercheurs expérimentés te demandent d'écrire des procédures qui montrent si l'utilisation de nombres décimaux a provoqué des erreurs d'arrondi, et qui donnent le résultat exact lorsque c'est le cas.

## 1. Donne le rapport des succès aux essais

Définis la procédure `success-ratios`, qui prend deux tableaux de même longueur, `successes` et `trials`.
À chaque position, `successes` contient le nombre de succès sur le nombre d'essais donné dans `trials`.

Renvoie un tableau contenant les fractions exactes correspondant aux succès sur les essais, dans le même ordre.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Trouve les probabilités sous forme de nombres décimaux

Définis la procédure `probabilities`, qui prend les deux mêmes tableaux.
Elle renvoie les mêmes rapports que dans la tâche 1, mais sous forme de nombres décimaux, comme le feraient les jeunes chercheurs.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Vérifie la moyenne des probabilités

Définis la procédure `check-mean`, qui prend les deux mêmes tableaux.

Calcule la moyenne des rapports exacts de la tâche 1 et la moyenne des nombres décimaux de la tâche 2.
Pour chacune, additionne les nombres, puis divise par le nombre d'éléments.

Convertis ensuite la moyenne exacte en nombre décimal, puis compare-la à la moyenne des nombres décimaux.

- Si elles sont égales, renvoie `#t`.
- Si elles diffèrent, renvoie la moyenne exacte.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Vérifie la probabilité d'événements indépendants

Définis la procédure `check-probability`, qui prend les deux mêmes tableaux.

Multiplie entre eux les rapports exacts de la tâche 1, et séparément les nombres décimaux de la tâche 2.
Convertis ensuite le produit exact en nombre décimal, puis compare-le au produit des nombres décimaux.

- S'ils sont égaux, renvoie `#t`.
- S'ils diffèrent, renvoie le produit exact.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Retrouve une fraction simple

Certains anciens comptes rendus ne donnent qu'une probabilité sous forme de nombre décimal, comme `0.333`, arrondie à partir d'une fraction que les chercheurs n'ont plus.
Les chercheurs expérimentés aimeraient retrouver une fraction probable.

Définis la procédure `simplest-ratio`, qui prend un nombre décimal `probability` et une tolérance exacte `tolerance`.
Elle renvoie la fraction exacte la plus simple, celle qui a le plus petit dénominateur, dont l'écart avec `probability` est inférieur ou égal à `tolerance`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
