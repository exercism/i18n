# Instructions

Dans cet exercice, tu vas analyser et nettoyer des fichiers de log un peu désordonnés à l'aide d'expressions régulières.

Tu as cinq tâches, chacune implémentée sous la forme d'une procédure.

## 1. Vérifie si une ligne de log est valide

Implémente la procédure `isValidLine` pour vérifier si une ligne de log commence par l'un des préfixes suivants&nbsp;:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Elle prend une _string_ `line` et renvoie `1` si la ligne est valide, `0` sinon.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Découpe une ligne de log sur des séparateurs personnalisés

Implémente la procédure `splitLogLine` pour découper une ligne de log en une liste de parties.
Un séparateur commence par `<`, se termine par `>` et contient zéro ou plusieurs caractères parmi `*`, `=`, `-` et `~`.

Elle prend une _string_ `line` et renvoie une liste de sous-chaînes.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Compte les lignes contenant un mot de passe entre guillemets

Implémente la procédure `countQuotedPasswords` pour compter combien de lignes de log contiennent le mot `password` (sans tenir compte de la casse) entre guillemets doubles.
D'autres textes peuvent apparaître avant ou après `password` à l'intérieur des guillemets.

Elle prend une liste de _strings_ `lines` et renvoie le nombre entier de lignes correspondantes.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Supprime les marqueurs de fin de ligne

Implémente la procédure `removeEndOfLineText` pour supprimer chaque occurrence de `end-of-line` suivie immédiatement d'un ou plusieurs chiffres.

Elle prend une _string_ `line` et renvoie la _string_ nettoyée.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Étiquette les lignes avec des noms d'utilisateur

Implémente la procédure `tagWithUserName` pour repérer les lignes qui mentionnent un utilisateur et les préfixer avec `[USR] <username> `.
Une mention d'utilisateur est constituée du mot `User` suivi d'un ou plusieurs caractères d'espacement et d'un nom d'utilisateur (un ou plusieurs caractères autres que des espaces).

Si `line` ne contient aucune mention d'utilisateur, renvoie `line` telle quelle.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
