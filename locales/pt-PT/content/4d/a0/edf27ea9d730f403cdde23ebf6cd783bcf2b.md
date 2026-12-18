# Sobre

## Valores predefinidos

Um parâmetro pode ter um valor predefinido.
Escreve-o depois do tipo do parâmetro, com `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Quando omites um argumento que tem um valor predefinido, o Lean usa esse valor.
Aqui, `scoreWithBonus 5` é o mesmo que `scoreWithBonus 5 1`.

Os argumentos continuam a ser passados por ordem.
Por isso, só podes omitir argumentos com valor predefinido no fim de uma chamada.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Argumentos nomeados

Também podes passar um argumento pelo nome do seu parâmetro, escrito `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Esta chamada mantém o `width` predefinido, mas define `height`.
Só com argumentos posicionais, não haveria forma de saltar `width`.

Os argumentos nomeados podem ser indicados em qualquer ordem e podem ser misturados com argumentos posicionais.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Os argumentos nomeados também tornam uma chamada mais fácil de ler, porque dizem o que significa cada valor.
