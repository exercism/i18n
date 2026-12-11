# Introduction

## Espaces de noms

Par défaut, les procédures et les variables de premier niveau en Tcl vivent dans l'espace de noms global (`::`).
À mesure que les programmes grossissent, tout mettre dans `::` expose à des collisions de noms.
Les espaces de noms regroupent des commandes et des variables liées dans des portées séparées, un peu comme les modules ou les paquets d'autres langages.

### Crée un espace de noms (`namespace eval`)

Utilise `namespace eval name script` pour créer un espace de noms (s'il n'existe pas déjà) et évaluer `script` à l'intérieur :

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

À l'intérieur de `namespace eval`, `proc` définit des commandes dans cet espace de noms plutôt que dans `::`.
En dehors de l'espace de noms, on appelle la commande en qualifiant son nom avec `::`, par exemple `math::double` ou `::math::double`.
Si on rappelle `namespace eval` avec le même nom, Tcl rouvre l'espace de noms existant et y évalue le nouveau script.

### Variables d'espace de noms (`variable`)

Utilise `variable` dans `namespace eval` pour déclarer une variable propre à l'espace de noms, et `variable` dans un `proc` pour faire le lien avec cette variable d'espace de noms :

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

Dans un `proc`, `variable value` relie le nom local `value` à `counter::value`, la variable de l'espace de noms où la procédure est définie, et non celui de l'appelant.

### Exporte des commandes et des ensembles

Au lieu d'obliger les appelants à taper `math::double` ou `counter::next`, tu peux exposer un espace de noms comme une seule commande avec des sous-commandes (comme `string` ou `dict`) grâce à `namespace export` et `namespace ensemble create` :

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

Seules les commandes exportées deviennent des sous-commandes de l'ensemble `math` ; `helper` reste privée à l'espace de noms (`math::helper`).
Tu peux lister plusieurs commandes dans `namespace export` ou passer `*` pour exporter toutes les commandes de l'espace de noms.

### Importe des commandes et l'espace de noms courant

Tu peux aussi amener directement dans la portée courante les commandes exportées d'un autre espace de noms avec `namespace import` :

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Dans un espace de noms ou une procédure, `namespace current` renvoie le nom pleinement qualifié de l'espace de noms courant (par exemple `::math` ou `::`).
