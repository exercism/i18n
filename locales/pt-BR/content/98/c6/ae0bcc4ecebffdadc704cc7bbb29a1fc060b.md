# Agrupamento e substituição

Toda a sintaxe do Tcl é regida por um pequeno conjunto de 12 regras conhecidas como [**Dodekalogue**][dodekalogue].
A maioria das linguagens usa regras de sintaxe separadas para palavras-chave, operadores e literais de string.
O Tcl, em vez disso, analisa cada script em comandos formados por palavras, aplica o agrupamento e a substituição a essas palavras em uma única passada da esquerda para a direita e passa as palavras resultantes para cada comando.

## Palavras e limites de agrupamento

Por padrão, o espaço em branco (espaços e tabulações) separa palavras, e novas linhas ou pontos e vírgula (`;`) separam comandos.
Para incluir espaços, novas linhas ou pontos e vírgula dentro de uma única palavra, você precisa delimitar a palavra com chaves `{}` ou aspas duplas `""`.

Uma regra crucial do Tcl é que aspas e chaves só fazem efeito quando aparecem como o **primeiro caractere** de uma palavra.
Se `"` ou `{` aparecer no meio de uma palavra, o Tcl o trata como um caractere literal comum:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Chaves (`{}`): agrupamento literal e adiado

As chaves agrupam tudo até a chave de fechamento correspondente em uma única palavra, sem realizar substituição de variáveis, de comandos ou por barra invertida:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

As chaves aninhadas dentro de `{...}` são rastreadas e preservadas como parte do valor, e é por isso que corpos de procedimentos, blocos `if` e expressões `expr` ficam entre chaves.
Como o Tcl conta o aninhamento de chaves mesmo dentro de `{...}`, qualquer chave literal desbalanceada dentro de uma palavra entre chaves precisa ser escapada com uma barra invertida (`\{` ou `\}`).

A única exceção à regra de "nenhuma substituição dentro de chaves" é a **barra invertida seguida de nova linha** (uma `\` bem no fim de uma linha): o Tcl substitui a barra invertida, a nova linha e os espaços ou tabulações iniciais da linha seguinte por um único espaço, mesmo dentro de chaves.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Aspas duplas (`""`): agrupamento com substituição

As aspas duplas agrupam tudo até a aspa de fechamento correspondente em uma única palavra, incluindo espaços, novas linhas e pontos e vírgula.
Diferente das chaves, as aspas duplas permitem substituição de variáveis (`$`), substituição de comandos (`[...]`) e substituição por barra invertida (`\`) dentro da palavra:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

O número exato da sua versão pode variar dependendo da instalação do Tcl.

## Substituição de variáveis (`$`)

Quando o Tcl encontra um `$`, ele lê o nome da variável e substitui pelo valor dela.
Existem duas formas:

- `$name`: lê uma variável formada por letras ASCII, dígitos e sublinhados.
- `${name}`: lê uma variável cujo nome contém caracteres fora de `[A-Za-z0-9_]`, ou separa o nome dos caracteres adjacentes.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Substituição de comandos (`[...]`)

Os colchetes `[...]` invocam um script Tcl aninhado e substituem a expressão entre colchetes pelo valor de retorno do último comando desse script:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

As substituições de comandos podem ficar aninhadas umas dentro das outras, e elas não criam novas fronteiras de palavra:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Uma substituição de comandos usada como uma palavra inteira é sempre exatamente um argumento, mesmo quando o resultado dela contém espaços:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Substituição por barra invertida (`\`)

Uma barra invertida `\` desativa o significado especial do próximo caractere ou produz um caractere de controle ou Unicode.
Os escapes mais comuns incluem:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: caracteres especiais literais.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: caracteres de controle padrão.
- `\xHH`: caractere hexadecimal de 2 dígitos.
- `\uHHHH` e `\UHHHHHHHH`: pontos de código Unicode de 4 e 8 dígitos (o Tcl 9 suporta escapes Unicode completos sem problemas).
- `\` seguida de uma nova linha: continuação de linha, que colapsa a barra invertida, a nova linha e a indentação inicial da linha seguinte em um único espaço.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Avaliação em uma única passada (sem reanálise)

O Tcl realiza as substituições em uma **única passada**, da esquerda para a direita.
O resultado de uma substituição de variável ou de comando nunca é reanalisado em busca de mais `$`, `[...]` ou caracteres que dividem palavras:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Como o Tcl não divide de novo os valores substituídos por causa dos espaços, uma variável que contém espaços continua sendo um único argumento quando passada a um comando:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Armadilhas comuns

- **Colocar aspas ou chaves no meio de uma palavra**: `set x hello"world"` mantém as aspas como caracteres literais; coloque aspas em volta da palavra inteira (`"helloworld"`).
- **Esquecer a `\` antes de um `$` ou `[` literal dentro de aspas duplas**: use chaves `{...}` quando nenhuma substituição for necessária, ou escape com `\$` e `\[` dentro de `"..."`.
- **Chaves desbalanceadas em comentários dentro de corpos de `proc`**: como o corpo de um `proc` é uma palavra entre chaves, um `{` ou `}` sem par, mesmo dentro de um comentário `#`, quebra a análise, a menos que seja escapado.

  ~~~~exercism/caution
  Este é um erro muito comum.

  Diferente da maioria das linguagens, o Tcl não reconhece comentários enquanto procura o fim de uma palavra entre chaves.
  Ele apenas conta chaves, então o texto de um comentário é tratado como qualquer outro texto.
  Os comentários só são reconhecidos depois, quando o corpo é avaliado como um script.
  Chaves balanceadas em um comentário são inofensivas, mas uma chave sem par desregula a contagem:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Um `}` sem par encerra o corpo antes da hora, então o restante do corpo pretendido é executado como comandos de nível superior.
  Evite o problema balanceando as chaves ou escapando-as (`\{`, `\}`) no comentário.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
