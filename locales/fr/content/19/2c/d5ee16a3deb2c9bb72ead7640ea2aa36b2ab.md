# Introduction

Lean ne mélange jamais les types en silence : un `Nat` n'est pas un `Int`, et une fonction qui attend un `Int` ne peut pas prendre un `Nat` tel quel.
Mais certaines conversions sont toujours sûres, et Lean les insère pour toi.
Ces conversions automatiques s'appellent des coercitions.

## De `Nat` à `Int`

Tout nombre naturel est aussi un entier, donc Lean convertit un `Nat` en `Int` partout où un `Int` est nécessaire.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

Dans `steps + change`, Lean voit un `Nat` et un `Int`, il convertit donc `steps` et fait l'addition sur `Int`.

## La flèche `↑`

Quand Lean affiche du code contenant une coercition, il marque la conversion par une flèche, `↑`.
`#check` affiche une expression et son type, sans l'évaluer.

```lean
#check steps + change -- ↑steps + change : Int
```

Pour demander une coercition là où Lean ne la devinerait pas, écris le type voulu après la valeur, entre parenthèses : `(steps : Int)`.
C'est ce qu'on appelle une annotation de type.
Tu n'as pas besoin d'écrire `↑` toi-même : c'est ainsi que Lean affiche une coercition qu'il a insérée.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

La seconde ligne reste sur `Nat`, où la soustraction s'arrête à `0`.

## Quand il n'y a pas de coercition

Convertir un `Int` en `Nat` n'est pas toujours possible : que devrait devenir `-7` ?
Il n'y a donc pas de coercition, et Lean signale une erreur.
C'est à toi de choisir une conversion :

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` transforme les nombres négatifs en `0`, et `natAbs` retire le signe.

## Des coercitions pour tes propres types

Une instance `Coe α β` indique à Lean comment transformer un `α` en un `β`.

```lean
structure Meters where
  value : Nat
  deriving Repr

structure Kilometers where
  value : Nat
  deriving Repr

instance : Coe Kilometers Meters where
  coe km := { value := km.value * 1000 }

def walk (distance : Meters) : String :=
  s!"walking {distance.value} m"

#eval walk ({ value := 3 } : Kilometers) -- "walking 3000 m"
```

Lean n'utilise une coercition que lorsque les types ne correspondent pas.
Si tu veux directement la valeur convertie, écris le type cible en annotation de type :

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

N'utilise des coercitions que pour des conversions toujours sûres et sans surprise, comme celles-ci.
