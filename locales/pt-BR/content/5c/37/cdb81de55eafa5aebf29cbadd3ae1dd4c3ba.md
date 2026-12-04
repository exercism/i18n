# Iteração de listas

Tcl trata a iteração sobre listas como um padrão geral e componível compartilhado entre `foreach`, `lmap` e `lfilter`.
Junto com `lseq` para gerar intervalos numéricos, esses comandos permitem construir, transformar, filtrar e percorrer listas sem contadores de índice manuais nem variáveis acumuladoras mutáveis.

## `foreach` com várias variáveis

Na sua forma geral, `foreach` aceita um ou mais pares de listas de variáveis e listas de valores antes do corpo do laço:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Quando uma lista armazena registros agrupados em sequência (como pares chave-valor, coordenadas ou tabelas planas), passe uma lista entre chaves de nomes de variáveis como `varlist1`:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Se o comprimento da lista não for um múltiplo exato da quantidade de variáveis, as variáveis que sobrarem na iteração final recebem `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` com várias listas

Para percorrer duas ou mais listas em sincronia, alterne argumentos de lista de variáveis e de lista de valores antes do corpo:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

O laço executa tantas iterações quantas a lista mais longa exigir.
As listas mais curtas produzem `""` quando seus elementos acabam.
Você também pode combinar o desempacotamento de várias variáveis e a iteração de várias listas em uma única chamada de `foreach`:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Transformar listas com `lmap`

`lmap` usa a mesma sinopse de `foreach`, mas retorna uma nova lista contendo o resultado do corpo de cada iteração:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

Usar `continue` dentro de `lmap` pula o acréscimo de um elemento nessa iteração, e `break` sai do laço antes da hora, retornando os elementos coletados até o momento:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

Prefira `lmap` a inicializar uma lista vazia e chamar `lappend` dentro de `foreach`.
Repare que `lmap` é baseado em valores e não modifica a lista de entrada.

## Filtrar listas com `lfilter` (Tcl 9.1)

`lfilter` (introduzido no Tcl 9.1) compartilha a mesma sinopse de laço:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Ele avalia `body` em cada iteração e mantém os elementos para os quais o script retorna um valor verdadeiro:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Nuances importantes de `lfilter`

- **O corpo é um script Tcl, não uma expressão `expr`**: escreva `{expr {$n > 3}}`, não `{$n > 3}`.
  Uma expressão solta como `{$n > 3}` tenta invocar o número substituído como nome de comando e falha.
- **Coleta com várias variáveis e várias listas**: quando `lfilter` usa várias variáveis ou várias listas, apenas o valor da **primeira variável da primeira lista de variáveis** é coletado no resultado:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` e `break`**: assim como em `lmap`, `continue` pula o elemento atual (sem mantê-lo), e `break` interrompe a iteração antes da hora e retorna os elementos coletados até o momento.

## Gerar sequências com `lseq` (Tcl 9.0)

`lseq` (introduzido no Tcl 9.0) gera uma lista de números (inteiros ou valores de ponto flutuante) sem precisar de um laço `for`:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

Você também pode especificar um passo com `by` ou uma contagem fixa de elementos com `count`:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### Armadilhas comuns com `lseq`

- **Direção e sinal do passo**: `lseq 5 to 1` usa automaticamente um passo de `-1`, mas, se você fornecer um passo `by` explícito cujo sinal se afasta do valor final (como `lseq 1 to 5 by -1`), `lseq` retorna uma lista vazia `{}`.
- **Sem a palavra-chave `from`**: `lseq` recebe `start` diretamente como primeiro argumento (`lseq 1 to 5`, não `lseq from 1 to 5`).
- **Arredondamento de ponto flutuante**: como em toda aritmética de ponto flutuante IEEE 754, passos fracionários podem acumular pequenas diferenças de arredondamento; prefira usar `lseq` com inteiros e aplicar a escala dentro de `lmap` quando valores decimais exatos forem necessários.
