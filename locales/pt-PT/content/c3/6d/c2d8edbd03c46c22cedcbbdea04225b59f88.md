# Lambdas e `apply`

Em Tcl, nem sempre precisas de definir um `proc` com nome para uma transformação ou um comparador curtos. Podes representar uma função anónima (uma **lambda**) como uma lista e invocá-la com `apply`.

## Definir e chamar lambdas (`apply`)

Uma lambda é uma lista de dois elementos `{argList body}`, e `apply lambda ?arg ...?` executa-a com os argumentos indicados:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Tal como o `proc`, o `argList` suporta vários parâmetros, valores por omissão (`{x {step 1}}`) e `args` variádicos:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Usar lambdas com `lmap`, `lfilter` e `lsort -command`

Como uma lambda é apenas um valor de lista, podes guardá-la numa variável, passá-la a um procedimento e aplicá-la dentro de `lmap` ou `lfilter`:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Para ordenar uma lista com uma ordem personalizada, o `lsort` aceita a opção `-command cmdPrefix`.
Um **prefixo de comando** é um comando (e quaisquer argumentos iniciais) ao qual o `lsort` acrescenta os dois elementos que estão a ser comparados como argumentos extra.
O teu comando de comparação tem de devolver um número inteiro negativo se o primeiro elemento vier antes do segundo, `0` se forem iguais, ou um número inteiro positivo se o primeiro vier depois do segundo.

Passa `[list apply $cmp]` como prefixo de comando para ordenar com uma lambda:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Repara que `[list apply $byScoreDesc]` constrói um prefixo de comando de dois elementos de forma segura, sem interpolação de strings.
