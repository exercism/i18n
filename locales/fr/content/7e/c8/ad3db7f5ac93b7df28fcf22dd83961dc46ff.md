# Introduction

## Expansion des paramètres

L'_expansion des paramètres_ désigne ce qui se passe lorsque bash remplace `$name` par une valeur.
Écrite avec des accolades, `${name...}`, elle peut aussi modifier la valeur au passage.

Imagine que tu as une variable qui contient un nom de fichier, par exemple `/home/alice/report.txt`, et que tu ne veux que le nom de base, `report.txt`.
Ou peut-être que tu veux remplacer `.txt` par `.bak` pour faire une sauvegarde.
Peut-être que tu veux utiliser une valeur par défaut quand aucun argument n'est passé à un script.
Tu pourrais appeler un autre programme pour modifier la _string_, mais bash sait faire tout cela lui-même dans le cadre de l'expansion des paramètres.

Certaines de ces formes te rappellent peut-être la section [Variables][variables].

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

La plupart des expansions de paramètres ne touchent pas à la variable elle-même.
Elles n'affectent que ce que produit l'expansion.
Pour conserver le résultat, affecte-le à une variable.

La plupart de ces formes fonctionnent aussi sur les paramètres positionnels, comme `${1%.txt}`.

### Longueur

`${#name}` donne le nombre de caractères de la valeur.
C'est différent de `$#`, qui donne le nombre d'arguments.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
Ce qui compte comme un caractère dépend de ta _locale_, c'est-à-dire des paramètres de langue de ton système.
Dans une locale UTF-8, `é` est un seul caractère.
Dans la locale `C`, bash compte les octets, et `é` en occupe deux.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Certains symboles qui ressemblent à un seul caractère, comme un emoji de drapeau, sont en réalité plusieurs caractères assemblés, et chacun est compté.
L'expansion de sous-chaîne compte de la même façon.
~~~~

### Sous-chaînes

`${name:offset:length}` extrait `length` caractères de la valeur stockée dans `name`, à partir de la position `offset`.
Le premier caractère est à la position 0.
Sans longueur, tu obtiens tout jusqu'à la fin.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Un décalage négatif compte depuis la fin de la valeur.
Que le décalage soit positif ou négatif, s'il atteint au-delà de la valeur, le résultat est vide.
Mets un espace avant le signe moins, car `:-` signifie autre chose, comme on le verra plus bas.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Supprimer un préfixe ou un suffixe

Ces expansions suppriment, à une extrémité de la valeur, le texte qui correspond à un motif.
Les motifs sont les motifs glob que tu as rencontrés dans [l'expansion des noms de fichiers][glob] et utilisés dans [les conditionnelles][conditionals] : `*`, `?` et `[...]`.
Ici, ils s'appliquent à la valeur, pas à des noms de fichiers.

| Expansion          | Supprime                               |
| ------------------ | -------------------------------------- |
| `${name#pattern}`  | la correspondance la plus courte au début |
| `${name##pattern}` | la correspondance la plus longue au début  |
| `${name%pattern}`  | la correspondance la plus courte à la fin  |
| `${name%%pattern}` | la correspondance la plus longue à la fin  |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Pour t'en souvenir : sur un clavier américain, `#` est à gauche de `%`, et `#` agit sur le début de la valeur.
Un symbole doublé en supprime davantage.

Le motif doit correspondre exactement au début (ou exactement à la fin) de la valeur.
Sinon, rien n'est supprimé.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Tu peux t'en servir pour obtenir le répertoire ou l'extension d'un chemin.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Si la valeur ne contient pas de `/`, ou pas de `.`, le motif ne correspond pas, et tu récupères la valeur entière.

Un usage courant consiste à découper une valeur à un séparateur.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Tu n'as pas besoin de guillemets à droite d'une affectation : bash n'y découpe pas la valeur en mots.
Si la valeur ne contient pas de `=`, rien n'est supprimé, et `key` comme `value` reçoivent la _string_ entière.

### Rechercher et remplacer

`${name/pattern/replacement}` remplace la première correspondance du motif.
`${name//pattern/replacement}` remplace toutes les correspondances.
La recherche et le remplacement sont _gourmands_ : chaque correspondance est aussi longue que possible.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Sans remplacement, les correspondances sont supprimées.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Commence le motif par `#` pour ne correspondre qu'au début de la valeur, ou par `%` pour ne correspondre qu'à la fin.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Pour faire correspondre un `/`, mets une barre oblique inverse devant.
Une barre oblique inverse permet aussi de faire correspondre `*` ou `?` littéralement.
En recherche et remplacement, écris `\#` ou `\%` pour faire correspondre un `#` ou un `%` littéral au début d'un motif.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
Dans bash 5.2 et versions ultérieures, `&` dans le remplacement représente le texte trouvé, même quand toute l'expansion est entre guillemets doubles.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Pour obtenir un `&` simple, mets une barre oblique inverse devant.
Les conseils et exemples de cette note valent pour bash 5.2 et versions ultérieures : les versions plus anciennes peuvent conserver la barre oblique inverse ou les guillemets dans le résultat.

Cela vaut aussi pour un `&` qui vient d'une variable.
Entoure cette variable de guillemets pour utiliser sa valeur telle quelle.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Guillemets et motifs

Mets des guillemets doubles autour de toute l'expansion, comme tu le ferais pour une variable ordinaire.
Le motif à l'intérieur fonctionne toujours comme un motif.

Si le motif vient d'une variable, `*`, `?` et `[...]` dans la valeur de la variable agissent comme des jokers.
Entoure cette variable de guillemets pour faire correspondre sa valeur littéralement.
Dans cet exemple, le `***` sans guillemets correspond à n'importe quel texte, donc la ligne entière est supprimée.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Valeurs par défaut

Ces expansions gèrent une variable qui pourrait ne pas avoir de valeur.
Une variable est _non définie_ si aucune valeur ne lui a jamais été donnée, et _vide_ si sa valeur est la _string_ vide, comme dans `name=""`.

| Expansion          | Si `name` n'est pas défini ou est vide              |
| ------------------ | --------------------------------------------------- |
| `${name:-word}`    | donne `word`                                        |
| `${name:=word}`    | affecte `word` à `name`, puis s'étend en cette valeur |
| `${name:?message}` | affiche `message` comme erreur et arrête le script  |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=` ne peut pas affecter de paramètres positionnels, utilise donc `:-` avec eux.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Avec `:?`, un script à qui il manque une valeur s'arrête sur une erreur.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

Le `1` juste avant le message est le nom du paramètre.
Le nom du script et le numéro de ligne dépendent de ton script.

Il existe aussi `${name:+word}`, qui fonctionne dans l'autre sens : il donne `word` seulement si `name` a une valeur.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Chacune de ces formes peut s'écrire sans les deux-points : `${name-word}`, `${name=word}`, `${name?message}` et `${name+word}`.
Dans ce cas, une valeur vide compte comme une valeur, et seule une variable non définie est considérée comme manquante.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Changer la casse

`^^` convertit une valeur en majuscules, et `,,` la convertit en minuscules.
Un seul `^` ou `,` ne change que le premier caractère.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

Changer la casse demande bash 4.0 ou une version ultérieure.
Le bash fourni avec macOS est plus ancien.

### Une expansion à la fois

Tu ne peux pas appliquer l'une de ces formes au résultat d'une autre : quelque chose comme `${${path##*/}%.*}` est une erreur.
Pour faire deux choses à une valeur, passe par deux étapes.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

Le manuel de bash décrit tout cela et davantage dans [Expansion des paramètres du shell][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
