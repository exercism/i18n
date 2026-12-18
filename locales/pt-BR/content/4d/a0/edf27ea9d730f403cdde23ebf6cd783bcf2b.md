# Sobre

## Valores padrão

Um parâmetro pode ter um valor padrão.
Escreva esse valor depois do tipo do parâmetro, usando `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Quando você omite um argumento que tem valor padrão, o Lean usa o valor padrão.
Aqui, `scoreWithBonus 5` é o mesmo que `scoreWithBonus 5 1`.

Os argumentos continuam sendo passados em ordem.
Por isso, só dá para omitir argumentos com valor padrão no final da chamada.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Argumentos nomeados

Você também pode passar um argumento pelo nome do seu parâmetro, escrito como `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Essa chamada mantém o valor padrão de `width`, mas define `height`.
Se usarmos apenas argumentos posicionais, não há como pular `width`.

Os argumentos nomeados podem ser informados em qualquer ordem e podem ser misturados com os posicionais.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Argumentos nomeados também deixam a chamada mais fácil de ler, porque dizem o que cada valor significa.
