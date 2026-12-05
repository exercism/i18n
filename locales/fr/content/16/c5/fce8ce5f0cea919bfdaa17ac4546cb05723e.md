# Exécute les tests

Pour exécuter les tests, lance cette commande depuis le répertoire de l'exercice :

```bash
$ julia runtests.jl
```

Pour exécuter les tests sur plusieurs _threads_ (nécessaire pour l'exercice Fréquence des lettres en parallèle, facultatif pour les autres exercices), lance :

```bash
julia -t auto runtests.jl
```

La forme `auto` utilisera tous les cœurs de ton ordinateur.
