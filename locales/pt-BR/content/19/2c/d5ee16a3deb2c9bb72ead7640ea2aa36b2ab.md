# Introdução

O Lean nunca mistura tipos em silêncio: um `Nat` não é um `Int`, e uma função que quer um `Int` não pode receber um `Nat` do jeito que está.
Mas algumas conversões são sempre seguras, e o Lean as insere para você.
Essas conversões automáticas são chamadas de coerções.

## De `Nat` para `Int`

Todo número natural também é um inteiro, então o Lean converte um `Nat` em um `Int` sempre que um `Int` é necessário.

```lean
def steps : Nat := 5
def change : Int := -3

def double (x : Int) : Int := x * 2

#eval double steps   -- 10
#eval steps + change -- 2
```

Em `steps + change`, o Lean vê um `Nat` e um `Int`, então converte `steps` e faz a soma em `Int`.

## A seta `↑`

Quando o Lean mostra um código com uma coerção, ele marca a conversão com uma seta, `↑`.
`#check` mostra uma expressão e o tipo dela, sem avaliá-la.

```lean
#check steps + change -- ↑steps + change : Int
```

Para pedir uma coerção onde o Lean não a adivinharia, escreva o tipo que você quer depois do valor, entre parênteses: `(steps : Int)`.
Isso se chama atribuição de tipo.
Você não precisa escrever `↑` por conta própria: é assim que o Lean mostra uma coerção que ele inseriu.

```lean
#eval (steps : Int) - 8 -- -3
#eval steps - 8         -- 0
```

A segunda linha continua em `Nat`, onde a subtração para em `0`.

## Quando não há coerção

Converter um `Int` em um `Nat` nem sempre é possível: o que `-7` deveria virar?
Por isso não existe coerção, e o Lean reporta um erro.
Você precisa escolher a conversão por conta própria:

```lean
#eval (-7 : Int).toNat  -- 0
#eval (-7 : Int).natAbs -- 7
#eval (12 : Int).toNat  -- 12
```

`toNat` transforma números negativos em `0`, e `natAbs` descarta o sinal.

## Coerções para os seus próprios tipos

Uma instância de `Coe α β` diz ao Lean como transformar um `α` em um `β`.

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

O Lean só usa uma coerção quando os tipos não batem.
Se você quiser o valor convertido diretamente, escreva o tipo de destino como uma atribuição de tipo:

```lean
#eval (({ value := 2 } : Kilometers) : Meters) -- { value := 2000 }
```

Use coerções só para conversões que são sempre seguras e nada surpreendentes, como estas.
