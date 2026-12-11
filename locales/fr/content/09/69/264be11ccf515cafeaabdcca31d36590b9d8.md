# Introduction

Une _string_ est une suite d'**octets**.
Pour les lettres simples de l'alphabet anglais, un octet correspond à un caractère.
La plupart des autres caractères, comme `é`, `世` ou `🌙`, occupent plusieurs octets.

## Octets et points de code

Unicode attribue à chaque caractère un nombre, appelé son **point de code**.
`A` vaut 65, `é` vaut 233 et `世` vaut 19990.

**UTF-8** est la façon habituelle de stocker ces nombres sous forme d'octets.
Chaque point de code occupe entre un et quatre octets.

L'opérateur `#` et les méthodes de _string_ que tu connais déjà travaillent sur les octets, pas sur les caractères :

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse` a le même problème : elle inverse les octets, ce qui brouille tout caractère codé sur plusieurs octets.

## La bibliothèque `utf8`

La bibliothèque `utf8` intégrée à Lua travaille avec les points de code.

`utf8.len` les compte :

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Si la _string_ n'est pas de l'UTF-8 valide (par exemple, si un caractère a été coupé en deux), `utf8.len` renvoie `nil`.

## Convertir entre caractères et nombres

`utf8.codepoint text` donne le point de code du premier caractère.
Pour lire un autre caractère, passe en deuxième argument la position en octets où il commence.
`utf8.char` fait l'inverse : elle transforme un ou plusieurs nombres en _string_ :

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Parcourir chaque caractère

`utf8.codes` s'utilise dans une boucle `for`.
À chaque tour, elle donne deux valeurs : la position en octets où commence un caractère, et son point de code :

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Utilise `utf8.char code` pour retransformer chaque nombre en caractère.
Si tu n'as pas besoin de la position, nomme-la `_`.

## Trouver les octets d'un caractère

Pour découper une _string_ par caractères, il faut savoir quels octets occupe chaque caractère.
`utf8.offset text, n` renvoie deux nombres : la position du premier et du dernier octet du `n`-ième caractère.
Une fonction MoonScript peut renvoyer plusieurs valeurs.
Pour garder les deux, écris deux noms de variables, séparés par une virgule, à gauche du `=` :

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Un `n` négatif compte depuis la fin, donc `-1` désigne le dernier caractère.

Pour prendre plusieurs caractères, utilise le début du premier et la fin du dernier :

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Si tu ne listes qu'une seule variable, comme pour `start`, tu n'obtiens que le premier nombre.

Si `n` vaut un de plus que le nombre de caractères, `utf8.offset` renvoie quand même un nombre : la position juste après la fin de la _string_.
Si `n` est plus grand que cela, elle renvoie `nil`.
Pour vérifier que le caractère `n` existe vraiment, compare `n` avec `utf8.len text`.
