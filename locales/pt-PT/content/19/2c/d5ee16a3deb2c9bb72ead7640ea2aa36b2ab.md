# Introdução

O Lean nunca mistura tipos em silêncio: um `Nat` não é um `Int`, e uma função que quer um `Int` não pode receber um `Nat` tal como está.
Mas algumas conversões são sempre seguras, e o Lean insere-as por ti.
Estas conversões automáticas chamam-se coerções.

## `Nat` para `Int`

Todo o número natural é também um inteiro, por isso o Lean converte um `Nat` num `Int` sempre que é preciso um `Int`.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

Em `steps + change`, o Lean vê um `Nat` e um `Int`, por isso converte `steps` e faz a adição sobre `Int`.

## A seta `↑`

Quando o Lean mostra código com uma coerção, assinala a conversão com uma seta, `↑`.
O `#check` mostra uma expressão e o seu tipo, sem a avaliar.

```lean
#check steps + change -- ↑steps + change : Int
```

Para pedir uma coerção onde o Lean não a adivinharia, escreve o tipo que queres depois do valor, entre parênteses: `(steps : Int)`.
A isto chama-se uma ascrição de tipo.
Não precisas de escrever `↑` tu próprio: é assim que o Lean mostra uma coerção que inseriu.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

A segunda linha fica em `Nat`, onde a subtração para em `0`.

## Quando não há coerção

Converter um `Int` num `Nat` nem sempre é possível: em que é que o `-7` se deveria tornar?
Por isso não há coerção, e o Lean dá um erro.
Tens de escolher tu a conversão:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

O `toNat` transforma os números negativos em `0`, e o `natAbs` retira o sinal.

## Coerções para os teus próprios tipos

Uma instância `Coe α β` diz ao Lean como transformar um `α` num `β`.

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

O Lean só usa uma coerção quando os tipos não coincidem.
Se quiseres o valor convertido diretamente, escreve o tipo de destino como uma ascrição:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Usa coerções apenas para conversões que são sempre seguras e nada surpreendentes, como estas.
