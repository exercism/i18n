# Tableaux

Les tableaux Tcl sont des tables de hachage associatives (clé de type _string_ vers valeur) implémentées au niveau de la variable. Chaque élément `arr(key)` se comporte comme une variable à part entière : on peut lui appliquer directement `set`, `append`, `lappend`, `incr` et `unset`.

## Syntaxe des tableaux et substitution des clés

Dans `$arr(key)` ou `set arr(key) value`, Tcl effectue la substitution des variables et des commandes sur `key`, mais pas le découpage en mots :

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Évite de mettre la clé entre guillemets à l'intérieur des parenthèses (`$qty("red apple")` cherche une clé dont le nom contient littéralement les guillemets !). Si tu veux interpoler un élément de tableau juste avant des lettres ou des chiffres, entoure toute la référence d'accolades : `${qty(red apple)}kg`.

## Les sous-commandes principales de `array`

- `array set arrName list` : remplit `arrName` à partir d'une liste clé-valeur de longueur paire. Appeler `array set arrName {}` crée un tableau vide si `arrName` n'existe pas encore.
- `array get arrName ?pattern?` : exporte les entrées correspondantes sous forme de liste plate clé-valeur (l'ordre n'est pas spécifié).
- `array names arrName ?mode? ?pattern?` : renvoie les clés correspondantes (`-exact`, `-glob` ou `-regexp` ; par défaut `-glob`).
- `array size arrName` : renvoie le nombre d'éléments (`0` si `arrName` n'existe pas).
- `array exists arrName` : renvoie `1` si `arrName` est un tableau, `0` s'il s'agit d'un scalaire ou s'il n'existe pas.
- `array unset arrName ?pattern?` : supprime les éléments correspondants, ou supprime toute la variable tableau quand `pattern` est omis.
- `array default set arrName value` (Tcl 9 / 8.7) : définit une valeur par défaut renvoyée à la lecture d'une clé absente via `$arrName(missing)`.

## Déboguer avec `parray` et le tableau global `env`

`parray arrName ?pattern?` affiche sur la sortie standard chaque élément correspondant de `arrName`, trié par clé, ce qui est bien pratique pendant une session de débogage interactive dans `tclsh`.

Tcl expose les variables d'environnement du processus à travers le tableau global intégré `env` :

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Modifier `env(VAR)` met à jour l'environnement hérité par les processus enfants lancés depuis Tcl.

## Passer des tableaux et choisir entre `array` et `dict`

Comme les tableaux ne sont pas des valeurs, tu ne peux pas écrire `return $myArray` ni passer `$myArray` comme argument d'une procédure. À la place, tu as deux possibilités :

1. convertir entre tableau et liste/dictionnaire avec `array get` et `array set` ;
2. passer le **nom** du tableau et le lier dans la procédure appelée avec `upvar`.

Dans Tcl moderne (8.5+ et 9.x), privilégie `dict` pour les données structurées qui circulent entre procédures par valeur ou qui ont besoin d'être imbriquées, et réserve `array` aux tables locales mutables, à `env` ou aux liaisons adossées à une variable (comme `-textvariable` ou `vwait`).
