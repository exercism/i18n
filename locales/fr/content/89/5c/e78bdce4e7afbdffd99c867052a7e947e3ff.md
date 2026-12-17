# Introduction

## Tableaux associatifs

Les tableaux associatifs utilisent des chaînes de caractères comme indices, et non des nombres.
Tout ce qui est décrit dans le concept [Tableaux][arrays] s'applique aux tableaux associatifs, avec quelques petites différences.
En général, on parle de « clé » plutôt que d'« indice » : les tableaux associatifs associent des clés à des valeurs.

### Déclarer un tableau associatif

Contrairement aux tableaux, les tableaux associatifs **doivent** être déclarés.
Utilise l'option `-A` de `declare` (ou de `local` dans une fonction) :

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Initialiser un tableau associatif

Les paires clé-valeur sont indiquées dans la liste entre parenthèses :

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Cela affiche :

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Sache que les tableaux associatifs ne sont **pas ordonnés**.
~~~~

La déclaration et l'initialisation peuvent se faire sur une seule ligne.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

Dans les versions récentes de Bash, l'initialisation peut utiliser une liste `(key value key value ...)`.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Cette syntaxe `(key value ...)` exige des mots distincts dans l'affectation composée, donc développer directement un autre tableau ne fonctionne **pas** comme prévu dans Bash 5.3+ :

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Au lieu de découper `"${kv[@]}"` en clés et en valeurs alternées, Bash traite toute l'expansion comme une seule clé avec une valeur vide (et échoue avec `bad array subscript` si `kv` est vide).
Pour remplir un tableau associatif à partir d'un tableau indexé, parcours ses indices deux par deux et affecte chaque paire explicitement.
~~~~

### Accéder aux valeurs

On utilise la même syntaxe que pour les tableaux indexés numériquement pour accéder aux éléments : `${mymap[$key]}`.

Les clés d'un tableau associatif ne sont pas évaluées dans un contexte arithmétique.
La syntaxe habituelle d'expansion de paramètre (le `$`) reste nécessaire.

### Vérifier si une clé existe

Utilise le test `-v`, comme pour les [tableaux indexés numériquement][arrays] :

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

Cela permet de distinguer une clé absente d'une clé dont la valeur est une chaîne vide.

### Affecter une valeur à un tableau associatif

L'affectation utilise la même syntaxe que pour les tableaux indexés numériquement :

```bash
mymap[$key]="$value"
```

### Supprimer une clé

Utilise la commande `unset`, comme tu l'as vu dans le concept [Tableaux][arrays].

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
Les apostrophes empêchent le _shell_ de développer `$key`, si bien que `unset` reçoit le texte littéral `mymap[$key]`.
La commande `unset` elle-même développe ensuite `$key` quand elle détermine quel élément supprimer.
Cela préserve aussi une clé contenant des espaces ou des caractères génériques.
~~~~

### Compter les clés

Le nombre de paires clé-valeur s'obtient avec la même syntaxe que la longueur d'un tableau :

```bash
echo "${#mymap[@]}"
```

### Itérer

Tu peux utiliser une boucle `for value in "${mymap[@]}"` pour itérer.
Cependant, on veut généralement aussi la clé qui va avec la valeur.

Utilise la syntaxe `"${!mymap[@]}"` que nous avons vue dans le concept [Tableaux][arrays].

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Cela affiche

```
second -> bar
first -> foo
third -> baz
```

N'oublie pas que les clés n'ont aucun ordre.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
