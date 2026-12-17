# Instructions

Dans cet exercice, tu vas traiter des lignes d'un fichier de journal.

Chaque ligne de journal est une _string_ de la forme suivante :

```text
[<LEVEL>]: <MESSAGE>
```

Il existe trois niveaux de journal :

- `INFO`
- `WARNING`
- `ERROR`

Toutes les _strings_ de cet exercice ne contiennent que des caractères ASCII, et le seul caractère d'espacement qu'elles comportent est l'espace.

Le fichier `log_levels.f90` déclare déjà les trois fonctions, mais chacune renvoie une _string_ vide.
Remplace chaque emplacement à compléter par ton propre code.
Chaque fonction prend un argument, `line`, la ligne de journal, de type `character(len=*)`, et renvoie une _string_ exactement aussi longue que nécessaire.

## 1. Récupère le message d'une ligne de journal

Complète la fonction `message`, qui renvoie le message d'une ligne de journal :

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Supprime les blancs au début et à la fin du message :

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

Le message lui-même peut contenir un deux-points.

## 2. Récupère le niveau de journal d'une ligne de journal

Complète la fonction `log_level`, qui renvoie le niveau de journal d'une ligne de journal, sans ses crochets :

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Reformate une ligne de journal

Complète la fonction `reformat`, qui renvoie le message, suivi d'un espace et du niveau de journal entre parenthèses :

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
