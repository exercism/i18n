# Instructions

Elena est la nouvelle responsable qualité d'une usine de journaux.
Comme elle vient d'arriver dans l'entreprise, elle a décidé de passer en revue certains processus de l'usine pour voir ce qui pourrait être amélioré.
Elle a découvert que les techniciens font beaucoup de contrôles qualité à la main.
Elle y voit une bonne occasion d'automatiser les choses et te demande, à toi développeur freelance, d'écrire un logiciel pour surveiller les machines.

## 1. Vérifie le niveau d'humidité de la pièce

Ta première mission consiste à surveiller le niveau d'humidité de la pièce de production.
Un capteur indique déjà l'humidité de la pièce, en pourcentage.

Définis la procédure `humidity-check`, qui prend le pourcentage d'humidité.

- Si l'humidité est supérieure à 70, lève une erreur avec `error`.
  Son who doit être `'humidity-check`, et son unique irritant l'humidité.
  À toi de choisir le message.
- Sinon, renvoie `#t`.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Détecte la surchauffe

Elena est très satisfaite de ta première mission et te demande de surveiller la température des machines.
En discutant avec un technicien, Greg, tu apprends que si la température d'une machine dépasse 500 °C, les techniciens commencent à s'inquiéter d'une surchauffe.

Chaque machine possède un capteur qui mesure sa température interne.
Le capteur est très sensible et tombe souvent en panne, et les techniciens doivent alors le remplacer.
Un capteur en panne indique `#f` au lieu d'une température.

Tu devras plus tard réagir différemment à ces deux problèmes, ils doivent donc lever des types d'exception différents.

Définis la procédure `temperature-check`, qui prend la température.

- Si le capteur est en panne, lève une violation d'assertion avec `assertion-violation`, avec `'temperature-check` comme who.
- Si la température est supérieure à 500, lève une erreur avec `error`.
  Son who doit être `'temperature-check`, et son unique irritant la température.
- Sinon, renvoie `#t`.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Définis une erreur de machine

Quand une machine a des problèmes, tu veux une seule exception qui les signale tous.

Définis le type d'enregistrement `machine-error`, avec deux champs :

- `humidity-problem` : un symbole qui nomme le problème d'humidité, ou `#f` s'il n'y en a pas ;
- `temperature-problem` : un symbole qui nomme le problème de température, ou `#f` s'il n'y en a pas.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Surveille la machine

Maintenant, rassemble les contrôles.
Définis la procédure `machine-monitor`, qui prend l'humidité et la température, et lance les deux contrôles.

- Le problème d'humidité est `'humidity-too-high` si `humidity-check` a levé une erreur, et `#f` sinon.
- Le problème de température est `'sensor-broken` si `temperature-check` a levé une violation d'assertion, `'overheating` s'il a levé une erreur, et `#f` sinon.
- S'il y a des problèmes, lève un enregistrement `machine-error` qui contient les deux.
- Si tout va bien, renvoie `#t`.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
