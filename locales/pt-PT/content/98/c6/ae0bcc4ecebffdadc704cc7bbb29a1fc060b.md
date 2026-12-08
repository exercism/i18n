# Aspas e substituição

Toda a sintaxe do Tcl é regida por um pequeno conjunto de 12 regras conhecido como [**Dodekalogue**][dodekalogue]. A maioria das linguagens usa regras de sintaxe próprias para palavras-chave, operadores e literais de string. O Tcl, em vez disso, analisa cada script em comandos formados por palavras, aplica o agrupamento e a substituição a essas palavras numa única passagem da esquerda para a direita e passa as palavras resultantes a cada comando.

## Palavras e fronteiras de agrupamento

Por predefinição, o espaço em branco (espaços e tabulações) separa palavras, e as mudanças de linha ou os pontos e vírgulas (`;`) separam comandos.
Para incluíres espaços, mudanças de linha ou pontos e vírgulas dentro de uma única palavra, tens de a agrupar com chavetas `{}` ou com aspas duplas `""`.

Uma regra crucial do Tcl é que as aspas e as chavetas só produzem efeito quando aparecem como o **primeiro caráter** de uma palavra.
Se `"` ou `{` aparecer a meio de uma palavra, o Tcl trata-o como um caráter literal comum:

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## Chavetas (`{}`): agrupamento literal e diferido

As chavetas agrupam tudo até à chaveta de fecho correspondente numa única palavra, sem efetuar substituição de variáveis, de comandos ou de barras invertidas:

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

As chavetas aninhadas dentro de `{...}` são contabilizadas e preservadas como parte do valor, e é por isso que os corpos de procedimentos, os blocos `if` e as expressões `expr` são envolvidos em chavetas.
Como o Tcl conta o aninhamento de chavetas mesmo dentro de `{...}`, qualquer chaveta literal desequilibrada dentro de uma palavra entre chavetas tem de ser escapada com uma barra invertida (`\{` ou `\}`).

A única exceção à regra de «nenhuma substituição dentro de chavetas» é a **barra invertida seguida de mudança de linha** (`\` mesmo no fim de uma linha): o Tcl substitui a barra invertida, a mudança de linha e quaisquer espaços ou tabulações iniciais da linha seguinte por um único espaço, mesmo dentro de chavetas.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## Aspas duplas (`""`): agrupamento com substituição

As aspas duplas agrupam tudo até à aspa de fecho correspondente numa única palavra, incluindo espaços, mudanças de linha e pontos e vírgulas.
Ao contrário das chavetas, as aspas duplas permitem substituição de variáveis (`$`), substituição de comandos (`[...]`) e substituição por barra invertida (`\`) dentro da palavra:

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

O número exato da tua versão pode variar consoante a instalação do Tcl.

## Substituição de variáveis (`$`)

Quando o Tcl encontra `$`, lê o nome da variável e substitui-o pelo respetivo valor.
Existem duas formas:

- `$name`: lê uma variável formada por letras ASCII, algarismos e sublinhados.
- `${name}`: lê uma variável cujo nome contém carateres fora de `[A-Za-z0-9_]`, ou separa o nome dos carateres adjacentes.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## Substituição de comandos (`[...]`)

Os parênteses retos `[...]` invocam um script Tcl aninhado e substituem a expressão entre parênteses retos pelo valor devolvido do seu último comando:

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

As substituições de comandos podem ser aninhadas umas dentro das outras e não criam novas fronteiras de palavras:

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

Uma substituição de comandos usada como uma palavra inteira é sempre exatamente um argumento, mesmo quando o resultado contém espaços:

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## Substituição por barra invertida (`\`)

Uma barra invertida `\` desativa o significado especial do caráter seguinte ou produz um caráter de controlo/Unicode.
Entre as sequências de escape comuns estão:

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: carateres especiais literais.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: carateres de controlo habituais.
- `\xHH`: caráter hexadecimal de 2 algarismos.
- `\uHHHH` e `\UHHHHHHHH`: pontos de código Unicode de 4 e de 8 algarismos (o Tcl 9 suporta sequências de escape Unicode completas sem problemas).
- `\` seguido de uma mudança de linha: continuação de linha, que reduz a barra invertida, a mudança de linha e a indentação inicial da linha seguinte a um único espaço.

```tcl
puts "A\tB\nSmile: \u263A"
```

## Avaliação numa única passagem (sem nova análise)

O Tcl efetua as substituições numa **única passagem**, da esquerda para a direita.
O resultado de uma substituição de variável ou de comando nunca é analisado de novo à procura de mais `$`, `[...]` ou carateres que separem palavras:

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Como o Tcl não volta a dividir pelos espaços os valores substituídos, uma variável que contém espaços continua a ser um único argumento quando é passada a um comando:

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## Armadilhas comuns

- **Colocar aspas ou chavetas a meio de uma palavra**: `set x hello"world"` mantém as aspas como carateres literais; coloca aspas em toda a palavra (`"helloworld"`).
- **Esquecer `\` antes de um `$` ou `[` literal dentro de aspas duplas**: usa chavetas `{...}` quando não é precisa qualquer substituição, ou escapa com `\$` e `\[` dentro de `"..."`.
- **Chavetas desequilibradas nos comentários dentro de corpos de `proc`**: como o corpo de um `proc` é uma palavra entre chavetas, um `{` ou `}` sem par, mesmo dentro de um comentário `#`, quebra a análise sintática a menos que seja escapado.

  ~~~~exercism/caution
  Este é um erro que se comete com frequência.
  
  Ao contrário da maioria das linguagens, o Tcl não reconhece comentários enquanto está a encontrar o fim de uma palavra entre chavetas.
  Só conta as chavetas, por isso o texto de um comentário é tratado como qualquer outro texto.
  Os comentários só são reconhecidos mais tarde, quando o corpo é avaliado como um script.
  Chavetas equilibradas num comentário são inofensivas, mas uma chaveta sem par desequilibra a contagem:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  Um `}` sem par termina o corpo mais cedo, por isso o resto do corpo pretendido é executado como comandos de nível superior.
  Evita o problema equilibrando as chavetas ou escapando-as (`\{`, `\}`) no comentário.
  ~~~~

[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
