# Indices

## Général

- Charge les modules avec `List = require 'pl.List'`, `Set = require 'pl.Set'` et `tablex = require 'pl.tablex'`.
- Relis la [documentation de Penlight][penlight-docs].

## 1. Écris le titre

- `List` crée une liste qui possède les méthodes `slice`, `map` et `join`.
- `slice` prend la première et la dernière position, et toutes les deux sont incluses.
- `map` peut utiliser une fonction qui récupère le nom d'un élément.

## 2. Trouve les articles abordables

- `filter` garde les éléments pour lesquels une fonction renvoie vrai, et `map` fabrique les noms.
- La fonction que tu passes à `filter` peut utiliser le paramètre `limit` de ta fonction.

## 3. Additionne les prix

- Utilise `map` pour créer une liste de prix, et `reduce` pour les additionner.
- Regarde ce que `reduce` renvoie pour une liste vide.

## 4. Trouve les _tags_ en commun

- `Set` crée un ensemble à partir d'une liste.
- L'un des opérateurs des ensembles donne les valeurs présentes dans les deux.

## 5. Rassemble tous les _tags_

- Crée un ensemble pour chaque élément, puis combine-les.
- L'un des opérateurs des ensembles donne les valeurs qui sont dans un ensemble ou dans l'autre, et `reduce` peut combiner les ensembles.
- Regarde ce que `reduce` renvoie pour une liste vide.

## 6. Vérifie les _tags_ requis

- Crée un ensemble des _tags_ voulus et un ensemble des _tags_ de l'élément.
- L'un des opérateurs des ensembles indique si toutes les valeurs du premier ensemble sont dans le second.
- Mets les ensembles entre parenthèses, comme dans `Set(wanted)`, quand l'appel est suivi d'un opérateur.

## 7. Prends un instantané

- `tablex.copy` ne copie que le premier niveau, et les tables à l'intérieur resteraient partagées.
- `tablex` possède une fonction qui copie aussi les tables à l'intérieur.

## 8. Trouve les champs modifiés

- Cherche un moyen d'obtenir les noms des champs des deux tables, y compris les champs qui ont été ajoutés ou supprimés.
- `tablex.keys` donne les clés d'une table sous forme de `List`.
- `tablex.deepcompare` compare deux valeurs par leur contenu, y compris les tables à l'intérieur.
- Un `List` possède les méthodes `filter` et `sort`, et `sort` renvoie la liste.

## 9. Renseigne les valeurs par défaut

- `tablex.merge` donne une nouvelle table, et ne modifie pas les deux tables.
- Réfléchis à laquelle des deux tables doit venir en dernier.
- Sans `true` comme dernier argument, `tablex.merge` ne donne que les champs présents dans les deux tables.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
