# Iteração de listas

A Tcl trata a iteração sobre listas como um padrão geral e composável, partilhado por `foreach`, `lmap` e `lfilter`.
Em conjunto com `lseq` para gerar intervalos numéricos, estes comandos permitem-te construir, transformar, filtrar e percorrer listas sem contadores de índice manuais nem variáveis acumuladoras mutáveis.

## `foreach` com várias variáveis

Na sua forma geral, `foreach` aceita um ou mais pares de listas de variáveis e listas de valores antes do corpo do ciclo:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Quando uma lista guarda registos agrupados de forma sequencial (como pares chave-valor, coordenadas ou tabelas planas), passa uma lista de nomes de variáveis entre chavetas como `varlist1`:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Se o comprimento da lista não for um múltiplo exato do número de variáveis, as variáveis que sobrarem na última iteração ficam definidas como `""`:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` com várias listas

Para percorrer duas ou mais listas em paralelo, alterna argumentos de lista de variáveis e de lista de valores antes do corpo:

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

O ciclo corre tantas iterações quantas a lista mais longa exigir.
As listas mais curtas produzem `""` quando os seus elementos se esgotam.
Também podes combinar a descompactação de várias variáveis com a iteração sobre várias listas numa única chamada de `foreach`:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Transformar listas com `lmap`

O `lmap` usa a mesma sinopse do `foreach`, mas devolve uma nova lista com o resultado do corpo de cada iteração:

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

Usar `continue` dentro de `lmap` faz com que nada seja acrescentado à lista nessa iteração, e `break` termina o ciclo antes do fim, devolvendo os elementos recolhidos até aí:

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

Dá preferência ao `lmap` em vez de inicializar uma lista vazia e chamar `lappend` dentro de um `foreach`.
Repara que o `lmap` trabalha por valor e não altera a lista de entrada.

## Filtrar listas com `lfilter` (Tcl 9.1)

O `lfilter` (introduzido no Tcl 9.1) partilha a mesma sinopse de ciclo:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Avalia o `body` em cada iteração e mantém os elementos para os quais o script devolve um valor booleano verdadeiro:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Principais pormenores do `lfilter`

- **O corpo é um script Tcl, não uma expressão `expr`**: escreve `{expr {$n > 3}}`, não `{$n > 3}`.
  Uma expressão simples como `{$n > 3}` tenta invocar o número substituído como nome de comando e falha.
- **Recolha com várias variáveis e várias listas**: quando o `lfilter` usa várias variáveis ou várias listas, só o valor da **primeira variável da primeira lista de variáveis** é recolhido para o resultado:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` e `break`**: tal como no `lmap`, `continue` salta o elemento atual (sem o guardar), e `break` interrompe a iteração antes do fim e devolve os elementos recolhidos até aí.

## Gerar sequências com `lseq` (Tcl 9.0)

O `lseq` (introduzido no Tcl 9.0) gera uma lista de números (inteiros ou valores de vírgula flutuante) sem precisares de um ciclo `for`:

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

Também podes indicar um passo com `by` ou um número fixo de elementos com `count`:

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

### Armadilhas comuns do `lseq`

- **Direção e sinal do passo**: `lseq 5 to 1` usa automaticamente um passo de `-1`, mas se indicares um passo `by` explícito cujo sinal se afasta do valor final (como `lseq 1 to 5 by -1`), o `lseq` devolve uma lista vazia `{}`.
- **Não existe a palavra-chave `from`**: o `lseq` recebe `start` diretamente como primeiro argumento (`lseq 1 to 5`, e não `lseq from 1 to 5`).
- **Arredondamento de vírgula flutuante**: como em toda a aritmética de vírgula flutuante IEEE 754, os passos fracionários podem acumular pequenas diferenças de arredondamento; quando precisares de valores decimais exatos, dá preferência a um `lseq` de inteiros escalado dentro do `lmap`.
