# Ajout aux instructions

## Comment cet exercice est implémenté en Python

`jigsaw_data(puzzle)` doit accepter un `dict` contenant les détails connus du puzzle et renvoyer un `dict` contenant les sept champs listés ci-dessus.
Utilise la clé `aspect_ratio` pour le rapport d'aspect, qui est représenté par un **_nombre décimal_**.
Les champs manquants seront omis du `dict` d'entrée.

Par exemple :

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

L'ordre des champs du `dict` n'a pas d'importance.
Les tests tolèrent une différence absolue allant jusqu'à `0.0000001` sur le rapport d'aspect.

## Messages d'exception

Tu dois [lever une `ValueError`][value-error] avec un **message explicite** quand les détails fournis ne permettent pas de déterminer un puzzle unique :

- Si plusieurs puzzles correspondent aux détails fournis, lève `ValueError("Insufficient data")`.
- Si aucun puzzle ne correspond à l'ensemble des détails fournis, lève `ValueError("Contradictory data")`.

Par exemple, un puzzle ne peut pas avoir trois lignes, quatre colonnes et treize pièces :

```python
raise ValueError("Contradictory data")
```

Les tests vérifient les messages d'erreur exacts, alors examine attentivement les résultats attendus.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
