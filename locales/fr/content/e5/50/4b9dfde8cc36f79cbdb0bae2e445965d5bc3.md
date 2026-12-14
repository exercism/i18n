# Instructions

Ton ami Linus est conducteur de locomotive et conduit des trains de marchandises entre les villes.
S'il est excellent pour conduire les trains, il l'est beaucoup moins pour la logistique et l'informatique.
Il aimerait faire appel à tes talents de programmeur pour organiser les détails des trains et corriger les erreurs dans les données d'itinéraire.

~~~~exercism/note
Cet exercice pourrait facilement être résolu en utilisant le découpage, l'indexation et diverses méthodes de `dict`.
Cependant, nous aimerions que tu t'entraînes à l'empaquetage, au dépaquetage et à l'affectation multiple pour résoudre chacune des tâches ci-dessous.
~~~~

## 1. Crée une liste de tous les wagons

Ton ami a noté l'identifiant (ID) de chaque wagon, mais il n'est jamais sûr du nombre de wagons que le système devra traiter à un moment donné.
Il serait bien plus simple, pour le reste du programme logistique, que ces données soient regroupées dans une `list` unifiée.

Implémente une fonction `get_list_of_wagons()` qui accepte un nombre arbitraire d'identifiants de wagon.
Chaque identifiant sera un entier positif.
La fonction doit ensuite `return` les identifiants donnés sous la forme d'une seule `list`.

```python
>>> get_list_of_wagons(1, 7, 12, 3, 14, 8, 5)
[1, 7, 12, 3, 14, 8, 5]
```

## 2. Corrige la liste des wagons

À ce stade, tu commences à te faire une idée des données et de la manière dont elles sont utilisées dans le programme logistique.
Le système d'identifiants attribue toujours l'ID **1** à la locomotive, et le reste des wagons du train reçoit un ID choisi au hasard, supérieur à **1**.

Ton ami a dû raccorder deux nouveaux wagons au train et a oublié de mettre à jour le système !
En ce moment, la locomotive (ID 1) se trouve en _troisième_ position dans la `list`.
Les deux nouveaux wagons doivent être déplacés à la fin de la `list`, sinon tout sera dans le désordre.

Pour compliquer les choses, ton ami vient de découvrir une seconde `list` qui semble contenir des identifiants de wagons manquants.
Tout ce dont il se souvient, c'est qu'une fois les nouveaux wagons déplacés, les identifiants de cette seconde `list` doivent être placés juste après la locomotive désignée.

Linus te serait vraiment reconnaissant de corriger ses erreurs et de consolider les données.

Implémente une fonction `fix_list_of_wagons()` qui prend deux `lists` contenant des identifiants de wagons.
Elle doit déplacer les deux premiers éléments de la première `list` à la fin, et insérer les valeurs de la seconde `list` derrière (_du côté droit de_) la locomotive (ID **1**).
La fonction doit ensuite `return` une `list` avec les modifications.

```python
>>> fix_list_of_wagons([2, 5, 1, 7, 4, 12, 6, 3, 13], [3, 17, 6, 15])
[1, 3, 17, 6, 15, 7, 4, 12, 6, 3, 13, 2, 5]
```

## 3. Ajoute les arrêts manquants

Maintenant que toutes les données des wagons sont correctes, Linus aimerait que tu mettes à jour les informations d'itinéraire du système.
Le long d'un itinéraire de transport, un train peut s'arrêter à quelques gares différentes pour charger et/ou décharger de la marchandise.
Chaque trajet peut avoir un nombre différent de ces points de livraison intermédiaires.
Ton ami aimerait que tu mettes à jour le `dict` d'itinéraire du système avec les informations de livraison manquantes ou supplémentaires.

Implémente une fonction `add_missing_stops()` qui accepte un `dict` d'itinéraire suivi d'un nombre variable d'arguments nommés.
Ces arguments peuvent prendre la forme d'un `dict` contenant un ou plusieurs arrêts, ou d'un nombre quelconque de paires nommées `stop_number=city`.
Ta fonction doit alors renvoyer le `dict` d'itinéraire mis à jour avec une `key` supplémentaire contenant une `list` de tous les arrêts ajoutés, dans l'ordre.

```python
>>> add_missing_stops({"from": "New York", "to": "Miami"},
                      stop_1="Washington, DC", stop_2="Charlotte", stop_3="Atlanta",
                      stop_4="Jacksonville", stop_5="Orlando")

{"from": "New York", "to": "Miami", "stops": ["Washington, DC", "Charlotte", "Atlanta", "Jacksonville", "Orlando"]}
```

## 4. Étends les informations d'itinéraire

Linus travaille sur le programme d'itinéraires et a remarqué que certains itinéraires manquent de détails importants.
Les informations d'itinéraire initiales ont été construites sous forme de `dict`, et ton ami aimerait que tu mettes à jour ce `dict` avec tout ce qui pourrait manquer.
Chaque itinéraire du système nécessite des détails légèrement différents, donc Linus préférerait vraiment une solution générique.

Implémente une fonction `extend_route_information()` qui accepte deux `dicts`.
Le premier `dict` contient les villes d'origine et de destination entre lesquelles passe l'itinéraire du train.

Le second `dict` contient d'autres détails d'itinéraire comme la vitesse, la longueur ou la température du train.
La fonction doit renvoyer un `dict` consolidé avec toutes les informations d'itinéraire.

~~~~exercism/note
Le second `dict` peut contenir des propriétés différentes ou plus nombreuses que celles montrées dans l'exemple.
~~~~

```python
>>> extend_route_information({"from": "Berlin", "to": "Hamburg"}, {"length": "100", "speed": "50"})
{"from": "Berlin", "to": "Hamburg", "length": "100", "speed": "50"}
```

## 5. Répare le dépôt de wagons

Quand Linus a inspecté le dépôt de wagons, il a remarqué que les wagons n'étaient pas stockés dans le bon ordre.
En plus d'un identifiant, chaque wagon a une couleur qui correspond au type de marchandise qu'il transporte.
Les wagons sont stockés dans le dépôt sous forme de grilles, où chaque colonne de la grille contient des wagons de la même couleur.

Cependant, le système logistique montre que les `lists` de wagons à stocker dans le dépôt ont leurs _lignes_ regroupées par couleur.
Mais pour que la grille de stockage fonctionne correctement, chaque _ligne_ doit contenir trois couleurs différentes afin que les _colonnes_ s'alignent par couleur.
Ton ami aimerait que tu réorganises les `lists` du dépôt de wagons, pour que les wagons soient stockés correctement.

Implémente une fonction `fix_wagon_depot()` qui accepte une `list` de trois éléments.
Chaque élément de la `list` est une sous-liste (ou « ligne ») qui contient trois `tuples`.
Chaque `tuple` est une paire `(<wagon ID>, <wagon color>)`.

Ta fonction doit renvoyer une `list` où les trois `lists` de « lignes » sont réorganisées afin que les wagons soient placés aux bonnes positions.

```python
>>> fix_wagon_depot([
                    [(2, "red"), (4, "red"), (8, "red")],
                    [(5, "blue"), (9, "blue"), (13,"blue")],
                    [(3, "orange"), (7, "orange"), (11, "orange")],
                    ])

[
[(2, "red"), (5, "blue"), (3, "orange")],
[(4, "red"), (9, "blue"), (7, "orange")],
[(8, "red"), (13,"blue"), (11, "orange")]
]
```
