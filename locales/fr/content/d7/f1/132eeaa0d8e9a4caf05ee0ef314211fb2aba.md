# Introduction

## Gestion des erreurs

En Tcl, les erreurs ne sont pas des objets d'exception à part : ce sont des **codes de retour**, accompagnés d'un message d'erreur et de métadonnées.
En plus de son résultat normal (la valeur produite par `return` ou par la dernière commande), chaque commande produit aussi un code de statut entier interne : `0` (`ok`) en cas de réussite normale et `1` (`error`) quand une erreur se produit.
En temps normal, tu ne vois que la valeur de résultat, car Tcl traite `0` (`ok`) en silence.
En revanche, quand une commande produit un code d'erreur (`1`), Tcl interrompt l'exécution normale et remonte la pile d'appels jusqu'à ce qu'un gestionnaire `try` ou `catch` l'intercepte, ou jusqu'à ce que le script se termine.

### Déclencher des erreurs (`error`, `throw` et `return -code error`)

Tcl propose trois façons principales de signaler une erreur :

- `error message` déclenche une erreur générique avec le message donné.
- `throw typeWords message` déclenche une erreur avec un code d'erreur structuré (des mots séparés par des espaces entre accolades, comme `{INPUT INVALID_PORT}`) et un `message` lisible par un humain.
- `return -code error -errorcode typeWords message` renvoie une erreur directement depuis une procédure, avec des métadonnées facultatives.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

Utilise `throw` (ou `return -code error -errorcode ...`) dès que le code appelant a besoin de distinguer par programme des catégories d'erreurs précises.

### Gestion structurée avec `try`

La commande `try` évalue un corps et oriente le traitement vers les clauses `trap`, `on` et `finally` :

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` intercepte les erreurs dont le `-errorcode` commence par `pattern` (par exemple, `trap {INPUT}` intercepte `{INPUT INVALID_PORT}`).
  Les clauses sont examinées dans l'ordre, donc place les motifs les plus précis avant les plus généraux.
- `on code {msgVar}` filtre selon le code de retour (`ok`, `error`, `return`, `break`, `continue` ou un entier).
  `on error` intercepte n'importe quelle erreur, quel que soit son `-errorcode`.
- `finally body` s'exécute toujours après la fin de `try` (et du gestionnaire correspondant, le cas échéant), que le bloc ait réussi ou déclenché une erreur.

La liste de variables `{msgVar}` peut aussi être `{}` si tu n'as pas besoin du message, ou `{msgVar optsVar}` pour capturer en plus un dictionnaire d'options (les dictionnaires sont abordés ailleurs dans le parcours d'apprentissage).

### Neutraliser rapidement une erreur avec `catch`

Pour des vérifications simples, `catch` évalue un script et renvoie son code de retour numérique (`0` pour `ok`, `1` pour `error`).
Il stocke aussi le résultat du script (ou son message d'erreur) dans une variable facultative :

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

Pour gérer plusieurs cas d'erreur ou garantir un nettoyage, préfère `try` à `catch`.
