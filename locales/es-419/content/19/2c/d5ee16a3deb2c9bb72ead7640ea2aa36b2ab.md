# Introducción

Lean nunca mezcla tipos en silencio: un `Nat` no es un `Int`, y una función que espera un `Int` no puede aceptar un `Nat` tal cual.
Pero algunas conversiones siempre son seguras, y Lean las inserta por ti.
Estas conversiones automáticas se llaman coerciones.

## De `Nat` a `Int`

Todo número natural también es un entero, así que Lean convierte un `Nat` a un `Int` siempre que se necesita un `Int`.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

En `steps + change`, Lean ve un `Nat` y un `Int`, así que convierte `steps` y hace la suma en `Int`.

## La flecha `↑`

Cuando Lean muestra código con una coerción, marca la conversión con una flecha, `↑`.
`#check` muestra una expresión y su tipo, sin evaluarla.

```lean
#check steps + change -- ↑steps + change : Int
```

Para pedir una coerción donde Lean no la adivinaría, escribe el tipo que quieres después del valor, entre paréntesis: `(steps : Int)`.
Esto se llama una adscripción de tipo.
No necesitas escribir `↑` tú mismo: es la forma en que Lean muestra una coerción que insertó.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

La segunda línea se queda en `Nat`, donde la resta se detiene en `0`.

## Cuando no hay coerción

Convertir un `Int` a un `Nat` no siempre es posible: ¿en qué debería convertirse `-7`?
Por eso no hay coerción, y Lean reporta un error.
Tienes que elegir una conversión tú mismo:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` convierte los números negativos en `0`, y `natAbs` quita el signo.

## Coerciones para tus propios tipos

Una instancia de `Coe α β` le dice a Lean cómo convertir un `α` en un `β`.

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

Lean solo usa una coerción cuando los tipos no coinciden.
Si quieres el valor convertido directamente, escribe el tipo de destino como una adscripción:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Usa coerciones solo para conversiones que siempre son seguras y no sorprenden, como estas.
