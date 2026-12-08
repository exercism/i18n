# Groupement et substitution

Toute la syntaxe de Tcl est régie par un petit ensemble de 12 règles connu sous le nom de [**Dodekalogue**][dodekalogue].
La plupart des langages utilisent des règles de syntaxe distinctes pour les mots-clés, les opérateurs et les littéraux de chaîne.
Tcl, lui, décompose chaque script en commandes faites de mots, applique le groupement et la substitution à ces mots en une seule passe de gauche à droite, puis transmet les mots obtenus à chaque commande.

## Mots et limites de groupement

Par défaut, les espaces blancs (espaces et tabulations) séparent les mots, et les retours à la ligne ou les points-virgules (`;`) séparent les commandes.
Pour inclure des espaces, des retours à la ligne ou des points-virgules dans un même mot, il faut l'entourer d'accolades `{}` ou de guillemets doubles `""`.

Une règle cruciale de Tcl : les guillemets et les accolades ne prennent effet que lorsqu'ils apparaissent comme **premier caractère** d'un mot.
Si `"` ou `{` apparaît au milieu d'un mot, Tcl le traite comme un caractère littéral ordinaire :

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Accolades (`{}`) : groupement différé et littéral

Les accolades regroupent en un seul mot tout ce qui précède l'accolade fermante correspondante, sans effectuer de substitution de variable, de commande ou de barre oblique inverse :

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

Les accolades imbriquées à l'intérieur de `{...}` sont suivies et conservées dans la valeur, ce qui explique pourquoi le corps des procédures, les blocs `if` et les expressions `expr` sont entourés d'accolades.
Comme Tcl compte les accolades imbriquées même à l'intérieur de `{...}`, toute accolade littérale non équilibrée dans un mot entre accolades doit être échappée avec une barre oblique inverse (`\{` ou `\}`).

La seule exception à la règle « pas de substitution dans les accolades » est la **barre oblique inverse suivie d'un retour à la ligne** (`\` tout à la fin d'une ligne) : Tcl remplace la barre oblique inverse, le retour à la ligne et les éventuels espaces ou tabulations en début de ligne suivante par un seul espace, même à l'intérieur d'accolades.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Guillemets doubles (`""`) : groupement avec substitution

Les guillemets doubles regroupent en un seul mot tout ce qui précède le guillemet fermant correspondant, y compris les espaces, les retours à la ligne et les points-virgules.
Contrairement aux accolades, les guillemets doubles autorisent, à l'intérieur du mot, la substitution de variable (`$`), la substitution de commande (`[...]`) et la substitution de barre oblique inverse (`\`) :

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

Ton numéro de version exact peut varier selon l'installation de Tcl.

## Substitution de variable (`$`)

Quand Tcl rencontre `$`, il lit le nom de la variable et le remplace par sa valeur.
Il existe deux formes :

- `$name` : lit une variable composée de lettres ASCII, de chiffres et de tirets bas.
- `${name}` : lit une variable dont le nom contient des caractères hors de `[A-Za-z0-9_]`, ou sépare le nom des caractères qui le suivent.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Substitution de commande (`[...]`)

Les crochets `[...]` appellent un script Tcl imbriqué et remplacent l'expression entre crochets par la valeur de retour de sa dernière commande :

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

Les substitutions de commande peuvent s'imbriquer les unes dans les autres et ne créent pas de nouvelles limites de mot :

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Une substitution de commande utilisée comme mot entier constitue toujours exactement un argument, même lorsque son résultat contient des espaces :

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Substitution de barre oblique inverse (`\`)

Une barre oblique inverse `\` désactive la signification particulière du caractère suivant ou produit un caractère de contrôle ou Unicode.
Les séquences d'échappement courantes incluent :

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}` : caractères spéciaux littéraux.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v` : caractères de contrôle standard.
- `\xHH` : caractère hexadécimal sur 2 chiffres.
- `\uHHHH` et `\UHHHHHHHH` : points de code Unicode sur 4 et 8 chiffres (Tcl 9 prend proprement en charge les échappements Unicode complets).
- `\` suivi d'un retour à la ligne : continuation de ligne, qui réduit la barre oblique inverse, le retour à la ligne et l'indentation en début de ligne suivante à un seul espace.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Évaluation en une seule passe (sans ré-analyse)

Tcl effectue les substitutions en **une seule passe**, de gauche à droite.
Le résultat d'une substitution de variable ou de commande n'est jamais ré-analysé à la recherche d'autres `$`, `[...]` ou caractères de séparation de mots :

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Comme Tcl ne re-découpe pas les valeurs substituées sur les espaces, une variable contenant des espaces reste un seul argument lorsqu'elle est passée à une commande :

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Pièges courants

- **Placer des guillemets ou des accolades au milieu d'un mot** : `set x hello"world"` conserve les guillemets comme caractères littéraux ; entoure le mot entier de guillemets (`"helloworld"`).
- **Oublier la barre oblique inverse devant un `$` ou un `[` littéral entre guillemets doubles** : utilise des accolades `{...}` quand aucune substitution n'est nécessaire, ou échappe avec `\$` et `\[` à l'intérieur de `"..."`.
- **Accolades non équilibrées dans les commentaires à l'intérieur d'un corps de `proc`** : comme le corps d'une `proc` est un mot entre accolades, une `{` ou une `}` sans correspondance, même dans un commentaire `#`, casse l'analyse sauf si elle est échappée.

  ~~~~exercism/caution
  C'est une erreur fréquemment commise.
  
  Contrairement à la plupart des langages, Tcl ne reconnaît pas les commentaires pendant qu'il cherche la fin d'un mot entre accolades.
  Il se contente de compter les accolades, si bien que le texte d'un commentaire est traité comme n'importe quel autre texte.
  Les commentaires ne sont reconnus qu'ensuite, lorsque le corps est évalué comme un script.
  Des accolades équilibrées dans un commentaire sont inoffensives, mais une accolade sans correspondance fausse le décompte :

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Une `}` sans correspondance termine le corps prématurément, si bien que le reste du corps prévu est exécuté comme des commandes de niveau supérieur.
  Évite le problème en équilibrant les accolades ou en les échappant (`\{`, `\}`) dans le commentaire.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
