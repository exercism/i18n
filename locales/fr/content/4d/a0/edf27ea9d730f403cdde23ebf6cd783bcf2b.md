# À propos

## Valeurs par défaut

Un paramètre peut avoir une valeur par défaut.
Écris-la après le type du paramètre, avec `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Quand tu omets un argument qui a une valeur par défaut, Lean utilise cette valeur par défaut.
Ici, `scoreWithBonus 5` équivaut à `scoreWithBonus 5 1`.

On passe toujours les arguments dans l'ordre.
Les arguments qui ont une valeur par défaut ne peuvent donc être omis qu'à la fin d'un appel.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Arguments nommés

On peut aussi passer un argument par le nom de son paramètre, en écrivant `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Cet appel conserve la valeur par défaut de `width`, mais fixe `height`.
Avec uniquement des arguments positionnels, il serait impossible d'omettre `width`.

On peut donner les arguments nommés dans n'importe quel ordre et les mélanger à des arguments positionnels.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Les arguments nommés rendent aussi un appel plus facile à lire, car ils indiquent à quoi correspond chaque valeur.
