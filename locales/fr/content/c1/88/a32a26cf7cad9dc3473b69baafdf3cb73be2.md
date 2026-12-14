# Instructions

Elon possède une collection de voitures télécommandées, et tu vas les modéliser en code.
Chaque voiture démarre avec une batterie pleine, parcourt une distance fixe chaque fois qu'on appuie sur le bouton et perd un peu d'énergie au fur et à mesure.

Ton module renvoie une seule classe, `RemoteControlCar`.

## 1. Construis une voiture

Définis la classe `RemoteControlCar`.
Son constructeur prend le nom de la voiture.
Une nouvelle voiture possède :

- `name` : le nom passé au constructeur.
- `battery` : `100`, le pourcentage d'énergie restante.
- `distance` : `0`, le nombre de mètres parcourus.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Conduis la voiture

Ajoute une méthode `drive`.
Chaque appel déplace la voiture de `20` mètres et consomme `1` pour cent de la batterie.

S'il reste à la batterie moins d'énergie qu'un déplacement n'en consomme, la voiture ne bouge pas et la batterie ne change pas.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Lis les afficheurs

Ajoute une méthode `display_distance` qui renvoie `Driven <distance> metres`.

Ajoute une méthode `display_battery` qui renvoie `Battery at <battery>%`, ou `Battery empty` quand la batterie est à `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personnalise une voiture

Fais en sorte que le constructeur prenne un deuxième argument facultatif : un tableau avec les clés `speed` et `drain`.

- `speed` est le nombre de mètres que la voiture parcourt à chaque déplacement.
  Range-le dans le champ `speed`.
  La valeur par défaut est `20`.
- `drain` est le pourcentage de batterie consommé à chaque déplacement.
  Range-le dans le champ `drain`.
  La valeur par défaut est `1`.

On peut omettre l'une des clés, ou le tableau entier.
Mets à jour `drive` pour qu'elle utilise ces champs.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Compte les voitures

Garde une trace du nombre de voitures construites, dans une propriété de classe appelée `cars_built` qui commence à `0`.

Donne à chaque voiture un champ `serial` : la première voiture construite a le numéro de série `1`, la deuxième a le numéro `2`, et ainsi de suite.

Ajoute une méthode `is_newest` qui renvoie `true` si aucune voiture n'a été construite après celle-ci, et `false` sinon.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Protège la voiture avec un code PIN

Ajoute une méthode `set_pin` qui enregistre un code PIN pour la voiture, et une méthode `unlock` qui prend une proposition et renvoie `true` si elle correspond au code PIN de la voiture.
`unlock` renvoie `false` si la proposition est fausse, ou si aucun code PIN n'a été défini.

Le code PIN doit être privé : il ne doit être stocké dans aucun champ de la voiture ni de la classe.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Fournis un bouton de télécommande

Ajoute une méthode `button` qui renvoie une fonction.
Appeler cette fonction, sans argument, fait avancer la voiture sur laquelle la méthode a été appelée.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
