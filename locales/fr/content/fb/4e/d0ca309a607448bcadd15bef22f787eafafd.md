# Booléens

En Tcl, les résultats booléens canoniques sont représentés par les entiers `1` (vrai) et `0` (faux).
Par ailleurs, les commandes et expressions Tcl acceptent un riche ensemble de _strings_ booléennes insensibles à la casse.
Tcl met en cache une représentation interne booléenne native dès la première vérification, ce qui garde les évaluations répétées rapides.

## Vocabulaire booléen et valeur de vérité

Tcl reconnaît deux catégories de valeurs qui se recoupent dans les contextes booléens, selon la commande utilisée :

| Catégorie | Valeurs vraies | Valeurs fausses | Accepté par |
| --- | --- | --- | --- |
| Littéraux booléens | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| Nombres quelconques | Tout entier ou flottant non nul (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (pas `string is boolean`) |

Les mots booléens sont **insensibles à la casse** (`True`, `YES`, `oFf`), et Tcl accepte aussi tout **préfixe non ambigu** d'un mot booléen (`t`, `tr`, `y`, `f`, `n`, `of`) :

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

La lettre seule `"o"` est rejetée (`expected boolean value but got "o"`) parce qu'elle est ambiguë entre `on` et `off`.
Dans le code que tu écris, préfère les `1`/`0` canoniques ou les mots complets `true`/`false` pour la clarté ; la correspondance par préfixe existe surtout pour gérer les saisies interactives ou de configuration.

~~~~exercism/note
Pourquoi Tcl accepte-t-il `yes`/`no`, `on`/`off` et des préfixes abrégés comme booléens ?
Tcl est né en 1988 comme langage de commandes interactif intégré à des outils de station de travail, si bien que `yes`/`no` et les raccourcis par préfixe (`y`, `n`, `t`, `f`) avaient été intégrés pour épargner de la frappe à l'invite de commandes.
`on` et `off` ont été ajoutés en 1992, pendant le développement initial de Tk, pour correspondre aux fichiers de ressources X11 (`.Xdefaults`) et aux options de widgets et de canaux de type interrupteur.
~~~~

### Les mots nus dans `expr`

À l'intérieur de `expr {...}`, les mots non entourés de guillemets sont normalement rejetés comme des erreurs de syntaxe (`invalid bareword`), à deux exceptions près : les mots booléens reconnus (y compris leurs préfixes non ambigus) et les flottants `Inf`/`NaN`.
Cela permet à `true`, `false`, `yes`, `no`, `on` et `off` d'apparaître directement comme littéraux dans des expressions entre accolades :

```tcl
puts [expr {true && !off}]
# => 1
```

## Opérateurs logiques et priorité dans `expr`

`expr` fournit trois opérateurs logiques, listés du plus prioritaire au moins prioritaire :

| Opérateur | Arité | Priorité | Description |
| --- | --- | --- | --- |
| `!` | Préfixe unaire | La plus haute | NON logique (`1` si l'opérande est faux, `0` s'il est vrai) |
| `&&` | Infixe binaire | Intermédiaire | ET logique avec court-circuit |
| `\|\|` | Infixe binaire | La plus basse | OU logique avec court-circuit |

Ces trois opérateurs renvoient toujours `1` ou `0` :

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### Évaluation en court-circuit

`&&` et `||` évaluent d'abord leur opérande gauche et n'évaluent l'opérande droit que si c'est nécessaire :

- Dans `a && b`, si `a` est faux, `expr` renvoie immédiatement `0` sans évaluer `b`.
- Dans `a || b`, si `a` est vrai, `expr` renvoie immédiatement `1` sans évaluer `b`.

Le court-circuit te permet de protéger une expression qui échouerait sinon sur une entrée invalide :

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

Comme `[string is boolean -strict $raw]` renvoie `0`, `expr` ne tente jamais d'interpréter `$raw` comme un booléen.

### Normaliser les valeurs avec `bool()`

Une `expr` à un seul opérande renvoie son opérande sans le convertir (`expr {"true"}` s'évalue en `"true"`, et `expr {42}` s'évalue en `42`).
Lorsqu'une procédure doit renvoyer un `1` ou `0` canonique à partir d'une variable qui pourrait contenir `"yes"`, `"false"` ou un nombre non booléen, enveloppe-la dans `bool()` (qui se résout en `::tcl::mathfunc::bool`) ou applique une double négation avec `!!` :

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### Opérateurs logiques et opérateurs bit à bit

Ne confonds pas les opérateurs logiques `&&` et `||` avec les opérateurs bit à bit à un seul caractère `&` et `|` :

- `&&` et `||` acceptent n'importe quel mot booléen ou nombre, court-circuitent et renvoient toujours `1` ou `0`.
- `&` et `|` n'acceptent que des **entiers** (ils échouent sur `"true"` ou `1.5`), évaluent **les deux** côtés d'emblée et calculent un résultat bit à bit (`expr {2 & 1}` vaut `0`, même si `2` et `1` sont tous deux vrais au sens booléen !).

## Inspecter les _strings_ booléennes avec `string is`

Pour valider un texte non fiable sans déclencher d'exception, utilise la famille de commandes `string is` :

- `string is boolean ?-strict? string` : renvoie `1` si `string` est un littéral booléen valide, et `0` sinon.
- `string is true ?-strict? string` : renvoie `1` si `string` est un littéral vrai valide (`1`, `true`, `yes`, `on`, ou un préfixe non ambigu).
- `string is false ?-strict? string` : renvoie `1` si `string` est un littéral faux valide (`0`, `false`, `no`, `off`, ou un préfixe non ambigu).

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

Comportements clés à retenir :

- **Passe toujours `-strict` pour valider** : historiquement, `string is <class> ""` renvoie `1` sur une _string_ vide, afin que les champs de formulaire interactifs puissent rester vides pendant la saisie.
  Passer `-strict` fait renvoyer `0` aux _strings_ vides.
- **Vocabulaire booléen uniquement** : contrairement à `expr` et `bool()`, `string is boolean` rejette les entiers et flottants généraux comme `2`, `-1`, `0x1` ou `0.0`.

## Pièges courants

- **Comparer des booléens avec `==`** : n'écris jamais `expr {$flag == true}` ni `expr {$flag == 1}`.
  En Tcl, `==` n'effectue une comparaison numérique que si les deux opérandes sont des nombres ; sinon, il compare des chaînes, si bien que `expr {"true" == 1}` et `expr {"yes" == "true"}` s'évaluent tous deux en `0` !
  Écris `expr {bool($flag)}` (ou `expr {!$flag}` pour la négation), et compare deux booléens pour leur équivalence logique avec `expr {bool($a) == bool($b)}`.
- **T'attendre à ce qu'une `expr {$flag}` à un seul argument renvoie `1` ou `0`** : `expr {$flag}` renvoie `"true"` si `$flag` vaut `"true"`.
  Utilise `expr {bool($flag)}` lorsqu'une valeur de retour `1` ou `0` est nécessaire.
- **Oublier `-strict` sur `string is boolean`** : `[string is boolean ""]` s'évalue en `1`, tandis que `expr {bool("")}` lève une erreur.
  Écris toujours `string is boolean -strict $val`.
- **Utiliser `&` ou `|` au lieu de `&&` ou `||`** : les opérateurs `&` et `|` seuls sont des opérateurs bit à bit sur des entiers qui ne court-circuitent pas et n'acceptent pas de mots comme `"true"`.
