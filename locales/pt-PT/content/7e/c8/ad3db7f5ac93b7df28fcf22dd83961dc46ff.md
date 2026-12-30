# Introdução

## Expansão de parâmetros

A _expansão de parâmetros_ é o que acontece quando o bash substitui `$name` por um valor.
Escrita com chavetas, `${name...}`, também pode alterar o valor à saída.

Imagina que tens uma variável com um nome de ficheiro, como `/home/alice/report.txt`, e só queres o nome base, `report.txt`.
Ou talvez queiras trocar `.txt` por `.bak` para fazer uma cópia de segurança.
Talvez queiras usar um valor predefinido quando um script não recebe nenhum argumento.
Poderias recorrer a outro programa para modificar a string, mas o bash consegue fazer tudo isto por si próprio como parte da expansão de parâmetros.

Algumas destas formas podem parecer-te familiares da secção [Variáveis][variables].

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

A maioria das expansões de parâmetros deixa a própria variável intacta.
Só afetam o que a expansão produz.
Para guardares o resultado, atribui-o a uma variável.

A maioria destas formas também funciona com parâmetros posicionais, como `${1%.txt}`.

### Comprimento

`${#name}` é o número de carateres do valor.
Isto é diferente de `$#`, o número de argumentos.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
O que conta como caráter depende da tua _locale_, as definições de idioma do teu sistema.
Num locale UTF-8, `é` é um caráter.
No locale `C`, o bash conta bytes, e `é` ocupa dois deles.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Alguns símbolos que parecem um único caráter, como um emoji de bandeira, são na verdade vários carateres unidos, e cada um é contado.
A expansão de substrings conta da mesma forma.
~~~~

### Substrings

`${name:offset:length}` retira `length` carateres do valor guardado em `name`, começando na posição `offset`.
O primeiro caráter está na posição 0.
Sem um comprimento, obténs tudo até ao fim.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Um offset negativo conta a partir do fim do valor.
Quer o offset seja positivo quer negativo, se ultrapassar o valor, o resultado fica vazio.
Coloca um espaço antes do sinal de menos, porque `:-` significa outra coisa, como veremos abaixo.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Remover um prefixo ou um sufixo

Estas expansões removem texto que corresponde a um padrão a partir de uma das pontas do valor.
Os padrões são os padrões glob que conheceste em [Expansão de nomes de ficheiros][glob] e que usaste em [Condicionais][conditionals]: `*`, `?` e `[...]`.
Aqui correspondem ao valor, não a nomes de ficheiro.

| Expansão           | Remove                          |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | a correspondência mais curta no início |
| `${name##pattern}` | a correspondência mais longa no início  |
| `${name%pattern}`  | a correspondência mais curta no fim   |
| `${name%%pattern}` | a correspondência mais longa no fim    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Para te lembrares qual é qual: num teclado dos EUA, `#` fica à esquerda de `%`, e `#` funciona na ponta esquerda do valor.
Um símbolo duplicado remove mais.

O padrão tem de corresponder exatamente ao início (ou exatamente ao fim) do valor.
Se não corresponder, não se remove nada.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Podes usar estas expansões para obter o diretório ou a extensão de um caminho.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Se o valor não tiver `/`, ou não tiver `.`, o padrão não corresponde e recebes o valor inteiro de volta.

Um uso comum é dividir um valor num separador.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Não precisas de aspas do lado direito de uma atribuição: o bash não divide aí o valor em palavras.
Se o valor não tiver `=`, não se remove nada e tanto `key` como `value` ficam com a string inteira.

### Procurar e substituir

`${name/pattern/replacement}` substitui a primeira correspondência do padrão.
`${name//pattern/replacement}` substitui todas as correspondências.
Procurar e substituir é _ganancioso_: cada correspondência é o mais longa possível.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Sem substituição, as correspondências são removidas.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Começa o padrão com `#` para corresponder apenas ao início do valor, ou com `%` para corresponder apenas ao fim.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Para corresponder a uma `/`, coloca uma barra invertida antes.
Uma barra invertida também faz com que `*` ou `?` correspondam literalmente.
Em procurar e substituir, escreve `\#` ou `\%` para corresponder a um `#` ou `%` literal no início de um padrão.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
No bash 5.2 e versões posteriores, `&` na substituição representa o texto correspondido, mesmo quando toda a expansão está entre aspas duplas.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

Para obteres um `&` simples, coloca uma barra invertida antes.
Os conselhos e exemplos nesta nota são para o bash 5.2 e versões posteriores: versões mais antigas podem manter a barra invertida ou as aspas no resultado.

Isto também se aplica a um `&` que vem de uma variável.
Coloca essa variável entre aspas para usares o valor tal como está.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Aspas e padrões

Coloca aspas duplas à volta de toda a expansão, como farias com uma variável simples.
O padrão lá dentro continua a funcionar como padrão.

Se o padrão vier de uma variável, `*`, `?` e `[...]` no valor da variável funcionam como curingas.
Coloca essa variável entre aspas para corresponder literalmente ao seu valor.
Neste exemplo, o `***` sem aspas corresponde a qualquer texto, por isso a linha inteira é removida.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Valores predefinidos

Estas expansões lidam com uma variável que pode não ter valor.
Uma variável está _não definida_ se nunca lhe foi dado um valor, e _vazia_ se o seu valor é a string vazia, como em `name=""`.

| Expansão           | Se `name` não estiver definida ou estiver vazia    |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | expande para `word`                                |
| `${name:=word}`    | atribui `word` a `name` e depois expande para esse valor |
| `${name:?message}` | imprime `message` como erro e para o script |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=` não pode atribuir a parâmetros posicionais, por isso usa `:-` com esses.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Com `:?`, um script a que falta um valor para com um erro.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

O `1` mesmo antes da mensagem é o nome do parâmetro.
O nome do script e o número da linha dependem do teu script.

Também existe `${name:+word}`, que funciona ao contrário: só expande para `word` se `name` tiver um valor.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Cada uma destas formas pode ser escrita sem os dois pontos: `${name-word}`, `${name=word}`, `${name?message}` e `${name+word}`.
Nesse caso, um valor vazio conta como valor, e só uma variável não definida é tratada como ausente.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Alterar maiúsculas e minúsculas

`^^` converte um valor em maiúsculas, e `,,` converte-o em minúsculas.
Um único `^` ou `,` altera apenas o primeiro caráter.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

Alterar maiúsculas e minúsculas requer o bash versão 4.0 ou posterior.
O bash que vem com o macOS é mais antigo.

### Uma expansão de cada vez

Não podes aplicar uma destas formas ao resultado de outra: algo como `${${path##*/}%.*}` dá erro.
Para fazer duas coisas a um valor, usa dois passos.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

O manual do bash descreve estas e outras em [Expansão de parâmetros da shell][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
