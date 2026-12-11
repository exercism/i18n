# Indices

## Général

- Définis la classe avec `oo::class create RemoteControlCar { ... }`.
- Chaque objet possède son propre espace de noms, donc utiliser `variable` dans le corps de `constructor` et des `method` permet de garder l'état de chaque voiture séparé.
- Consulte le [manuel Tcl de oo::class][class-man], le [manuel Tcl de my][my-man] et le [manuel Tcl de self][self-man] pour tous les détails.

## 1. Crée une voiture télécommandée toute neuve

- Déclare `constructor {} { ... }` dans le corps de la classe `RemoteControlCar` ; il s'exécute automatiquement quand une voiture est créée avec `new` ou `create`.
- `variable` accepte une valeur initiale facultative (`variable name value`), ce qui permet de déclarer et d'initialiser chaque variable d'instance en une seule commande dans le constructeur.

## 2. Affiche la distance parcourue

- Les méthodes ne voient pas automatiquement les variables d'instance déclarées dans le constructeur ; utilise `variable` dans `distanceDisplay` pour lier `distance` à la portée de la méthode.
- Une fois la liaison faite, interpole-la dans la chaîne d'affichage décrite dans les instructions.

## 3. Affiche le pourcentage de batterie

- Lie `battery` à `batteryDisplay` avec `variable`, comme tu l'as fait pour `distance`.
- Traite d'abord le cas de la batterie vide avec un test conditionnel, puis formate le pourcentage restant (les accolades comme `${battery}` séparent clairement le nom de la variable du `%` final).

## 4. Conduis la voiture

- Lie `battery` et `distance` dans `method drive {}` avec `variable`.
- Protège les mises à jour avec `if {$battery > 0}` et utilise `incr` pour mettre à jour `distance` et `battery`.

## 5. Signale l'état et l'identité de l'objet

- Dans une méthode, `my` appelle une autre méthode sur l'objet courant, si bien que `status` peut réutiliser `distanceDisplay` et `batteryDisplay` et combiner leurs résultats.
- Appelé sans argument, `self` renvoie le nom de commande de l'objet courant, que `carName` peut renvoyer directement.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
