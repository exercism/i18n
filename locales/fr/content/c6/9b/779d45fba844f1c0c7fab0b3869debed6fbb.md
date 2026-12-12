# À propos

Le module `re` reconnaît des **grammaires d'expressions d'analyse** (PEG, pour _Parsing Expression Grammars_) écrites sous forme de texte.
Il s'appuie sur la bibliothèque LPeg et se charge avec `require 're'`.
Les PEG savent faire ce que les motifs Lua ne savent pas faire : choisir entre plusieurs alternatives, répéter des groupes, regarder en avant et reconnaître des structures imbriquées.

## Fonctions

| Fonction | Résultat |
| --- | --- |
| `re.match subject, pattern, init` | pour une correspondance à partir de `init` (1 par défaut) : les captures ou, en l'absence de captures, la position après la correspondance |
| `re.find subject, pattern, init` | les positions de début et de fin de la première correspondance à partir de `init` ; les captures ne sont pas renvoyées |
| `re.gsub subject, pattern, repl` | le sujet avec toutes les correspondances remplacées |
| `re.compile pattern, defs` | un objet motif réutilisable |

`match` et `find` renvoient `nil` en cas d'échec.
`match` est **ancré** : il n'essaie qu'à la position de départ.
Le motif n'a pas besoin de consommer tout le sujet, donc termine-le par `!.` quand c'est nécessaire.

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

L'argument `repl` de `re.gsub` peut être une _string_, un tableau ou une fonction.
Dans une _string_, `%1` désigne la première capture et `%0` la correspondance entière ; utilise `%0` quand le motif n'a pas de capture.
Un tableau est indexé par la première capture, ou par la correspondance entière, et un résultat `nil` laisse la correspondance inchangée.
Contrairement à `string.gsub`, une fonction ne doit pas renvoyer `nil` ni `false`, et un tableau ne doit pas contenir `false`, sinon `re.gsub` lève une erreur.
Renvoie la correspondance elle-même pour la laisser inchangée.

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## Syntaxe

Les espaces entre les parties d'un motif sont ignorés, et `--` commence un commentaire.

| Motif | Correspond à |
| --- | --- |
| `'text'`, `"text"` | du texte littéral ; il n'y a pas de séquences d'échappement entre les guillemets |
| `[abc]`, `[a-z]`, `[^a-z]` | un caractère présent dans un ensemble, ou absent |
| `.` | n'importe quel caractère |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | lettre, chiffre, lettre ou chiffre, espace, minuscule, majuscule, ponctuation, chiffre hexadécimal, caractère de contrôle ; une majuscule nie la classe |
| `%nl` | un saut de ligne |
| `p q` | une séquence |
| `p / q` | un choix ordonné |
| `p?`, `p*`, `p+` | facultatif, zéro ou plus, un ou plus |
| `p^n`, `p^+n`, `p^-n` | exactement, au moins, au plus `n` |
| `&p`, `!p` | prédicat positif (et), prédicat négatif (non) |
| `(p)` | un regroupement |
| `name`, `<name>` | une règle de la grammaire ; les deux formes sont équivalentes |

Pour reconnaître un caractère de citation, entoure-le de l'autre type de guillemet.

Plusieurs habitudes des motifs Lua ne se transposent pas :

- Les parenthèses ne font que regrouper ; utilise `{ }` pour capturer.
- `%` ne peut pas échapper un caractère de ponctuation, même dans un ensemble.
- Il n'y a pas de répétition `$` ni `-` ; utilise `!.` pour la fin du sujet.
- `^` sert pour les comptages, et à l'intérieur d'un ensemble pour le nier.

Dans un ensemble, une classe suivie d'une lettre, d'un chiffre ou de `_` est lue comme un nom plus long, donc `[%d_]` est une erreur.
Place ces caractères avant la classe : `[_%d]`.

## Sémantique des PEG

Un motif Lua peut rendre des caractères et réessayer quand la suite du motif échoue.
Un PEG ne peut pas revenir sur un choix ou une répétition qui a déjà réussi.

Dans `p / q`, une fois que `p` a réussi, `q` n'est jamais essayé, même si quelque chose échoue plus loin :

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

La répétition est elle aussi **possessive** : elle prend tout ce qu'elle peut et ne rend rien.

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

Utilise des prédicats pour indiquer où une répétition doit s'arrêter, par exemple `(!'end' .)*`.

Un prédicat regarde en avant sans rien consommer : `&p` ne réussit que si `p` correspond ici, et `!p` ne réussit que si `p` ne correspond pas.

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

Il n'y a pas d'option pour ignorer la casse.
Écris les deux casses, par exemple `[Oo][Kk]`, ou passe d'abord le sujet en minuscules.

## Grammaires

Une grammaire est une liste de règles `name <- pattern`.
La reconnaissance commence par la première règle.
Les règles peuvent être récursives, ce qui rend les structures imbriquées faciles à décrire :

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

Une règle doit consommer quelque chose avant de s'appeler elle-même.
Une règle comme `sum <- sum '+' %d+` est **récursive à gauche**, et `re` la rejette.
Écris-la plutôt avec une répétition : `sum <- %d+ ('+' %d+)*`.

Une _string_ `[[...]]` se termine au premier `]]`, donc utilise `[=[...]=]` pour un motif qui contient `]]`.

## Captures

| Motif | Produit |
| --- | --- |
| `{p}` | le texte reconnu par `p`, suivi des captures qu'il contient |
| `{}` | la position courante |
| `{\| p \|}` | un tableau des captures de `p` |
| `{:name: p :}` | la capture de `p` (ou le texte reconnu s'il n'y en a pas), rangée sous `name` dans le tableau englobant |
| `{~ p ~}` | le texte reconnu par `p`, chaque capture interne remplacée par sa valeur |
| `=name` | le même texte que celui capturé par le groupe `name` |
| `p -> 'text'` | la _string_, avec `%1`, `%2`, ... remplacés par les captures |
| `p -> number` | uniquement la capture portant ce numéro |
| `p -> {}` | un tableau des captures, comme `{\| p \|}` |
| `p -> name` | le résultat de la fonction `name`, ou une recherche si `name` est un tableau |

### Captures nommées

Les groupes nommés construisent des tableaux avec des clés :

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### Substitution

`{~ ~}` copie le texte reconnu, en remplaçant les parties capturées :

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### Rétroréférences

`=name` exige à nouveau le même texte.
Ci-dessous, `! =quote .` signifie « n'importe quel caractère qui n'est pas la citation d'ouverture » :

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## Définitions

Le deuxième argument de `re.compile` est un tableau de valeurs que la grammaire peut nommer.
`re.match` n'en prend pas, donc compile d'abord.

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

Un nom placé après `%` vient aussi de ce tableau, ce qui permet de réutiliser un motif compilé :

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### Captures pendant la reconnaissance

`p => name` appelle la fonction **pendant la reconnaissance**, sous la forme `name(subject, position, ...)`.
`position` se situe juste après le texte reconnu par `p`, et `...` sont ses captures, ou la correspondance entière s'il n'y en a pas.
Renvoyer `true` accepte la correspondance, et `false` ou `nil` la rejette.
Les captures de `p` ne sont pas renvoyées par `match` :

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### Accumulation

`p >> name` combine les captures de gauche à droite.
Il suit une capture précédente, qui sert de valeur de départ.
La fonction est appelée avec la valeur courante et les captures de `p`, et son résultat devient la nouvelle valeur :

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## Quand utiliser quoi

Les motifs Lua suffisent pour trouver ou remplacer des formes simples, et ne demandent aucune bibliothèque.
Passe à `re` quand tu as besoin d'alternatives, de groupes répétés, de regard en avant ou d'imbrication.
Pour construire des motifs à partir de valeurs MoonScript plutôt que de texte, utilise la bibliothèque LPeg sous-jacente.
