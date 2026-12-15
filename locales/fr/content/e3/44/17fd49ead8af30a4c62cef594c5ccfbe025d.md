# Instructions

Tu t'occupes de la table des accessoires pour la pièce de théâtre de l'école.
Les accessoires forment un dictionnaire qui associe le nom d'un accessoire au nombre d'exemplaires disponibles.

Avant que le rideau ne se lève, les comédiens viennent demander si l'on peut prendre un accessoire.
Tu consultes la table et tu leur réponds ; tu ne remets encore rien.
Aucune de ces tâches ne modifie le dictionnaire.

Les trois tâches se trouvent dans la classe `MISSING_PROPS`.

## 1. Combien en a-t-on ?

Renvoie le nombre d'exemplaires d'un accessoire.
Si l'accessoire n'est pas du tout sur la table, lève la _string_ `"Unknown prop: "` suivie de son nom.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Note la différence entre zéro exemplaire d'un accessoire et un accessoire qui n'existe pas.
Un accessoire listé avec un zéro est connu ; il est simplement épuisé.

## 2. Peut-on en prendre un ?

Renvoie combien il en resterait si on en prenait un.
Ne modifie pas le dictionnaire : ce n'est qu'une vérification.
Si l'accessoire est listé mais qu'il n'en reste aucun, lève `"Out of "` suivi de son nom.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Un accessoire qui n'est pas du tout sur la table doit quand même lever `"Unknown prop: ..."`, et tu ne devrais pas avoir à écrire ce message deux fois.

## 3. Rends compte

Renvoie un message au lieu de lever une erreur, quoi qu'il arrive.
C'est la réponse que l'on relit au comédien et, comme à la tâche 2, elle ne modifie pas le dictionnaire.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Quand on peut en prendre un, le message est `"Took "`, le nom, `", "`, combien il en resterait, et `" left"`.
Quand on ne peut pas en prendre un, le message est exactement ce qui a été levé.
