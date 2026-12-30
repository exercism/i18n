# Introdução

## Expansão de parâmetros

A _expansão de parâmetros_ é o que acontece quando o bash substitui `$name` por um valor.
Escrita com chaves, `${name...}`, também pode alterar o valor durante a expansão.

Imagine que você tem uma variável que guarda um nome de arquivo, como `/home/alice/report.txt`, e você quer apenas o nome base, `report.txt`.
Ou talvez você queira trocar `.txt` por `.bak` para fazer um backup.
Talvez você queira usar um valor padrão quando um script não recebe nenhum argumento.
Você poderia recorrer a outro programa para modificar a string, mas o bash consegue fazer tudo isso sozinho como parte da expansão de parâmetros.

Algumas dessas formas podem ser familiares da seção [Variáveis][variables].

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

A maioria das expansões de parâmetros deixa a própria variável intacta.
Elas só afetam o que a expansão produz.
Para guardar o resultado, atribua-o a uma variável.

A maioria dessas formas também funciona com parâmetros posicionais, como `${1%.txt}`.

### Comprimento

`${#name}` é o número de caracteres no valor.
Isso é diferente de `$#`, o número de argumentos.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
O que conta como caractere depende do seu _locale_, as configurações de idioma do seu sistema.
Em um locale UTF-8, `é` é um caractere.
No locale `C`, o bash conta bytes, e `é` ocupa dois deles.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

Alguns símbolos que parecem um único caractere, como um emoji de bandeira, na verdade são vários caracteres unidos, e cada um deles é contado.
A expansão de substrings conta da mesma forma.
~~~~

### Substrings

`${name:offset:length}` pega `length` caracteres do valor armazenado em `name`, começando na posição `offset`.
O primeiro caractere está na posição 0.
Sem comprimento, você obtém tudo até o final.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

Um deslocamento negativo conta a partir do final do valor.
Seja o deslocamento positivo ou negativo, se ele ultrapassar o valor, o resultado é vazio.
Coloque um espaço antes do sinal de menos, porque `:-` significa outra coisa, como veremos abaixo.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### Removendo um prefixo ou um sufixo

Essas expansões removem texto que corresponde a um padrão em uma extremidade do valor.
Os padrões são os padrões glob que você viu em [Expansão de nomes de arquivos][glob] e usou em [Condicionais][conditionals]: `*`, `?` e `[...]`.
Aqui eles correspondem ao valor, não a nomes de arquivos.

| Expansão          | Remove                         |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | a menor correspondência no início |
| `${name##pattern}` | a maior correspondência no início  |
| `${name%pattern}`  | a menor correspondência no final   |
| `${name%%pattern}` | a maior correspondência no final    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

Para lembrar qual é qual: em um teclado dos EUA, `#` fica à esquerda de `%`, e `#` funciona na extremidade esquerda do valor.
Um símbolo dobrado remove mais.

O padrão precisa corresponder exatamente ao início (ou exatamente ao final) do valor.
Se não corresponder, nada é removido.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

Você pode usar essas formas para obter o diretório ou a extensão de um caminho.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

Se o valor não tiver `/` ou não tiver `.`, o padrão não corresponde, e você recebe o valor inteiro de volta.

Um uso comum é dividir um valor por um separador.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

Você não precisa de aspas no lado direito de uma atribuição: o bash não divide o valor em palavras ali.
Se o valor não tiver `=`, nada é removido, e tanto `key` quanto `value` recebem a string inteira.

### Busca e substituição

`${name/pattern/replacement}` substitui a primeira ocorrência do padrão.
`${name//pattern/replacement}` substitui todas as ocorrências.
A busca e a substituição são _gananciosas_: cada correspondência é a mais longa possível.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

Sem uma substituição, as correspondências são removidas.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

Comece o padrão com `#` para corresponder apenas ao início do valor, ou com `%` para corresponder apenas ao final.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

Para corresponder a uma `/`, coloque uma barra invertida antes dela.
Uma barra invertida também faz com que `*` ou `?` correspondam literalmente.
Em busca e substituição, escreva `\#` ou `\%` para corresponder a um `#` ou `%` literal no início de um padrão.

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

Para obter um `&` literal, coloque uma barra invertida antes dele.
Os conselhos e exemplos desta nota são para o bash 5.2 e versões posteriores: versões mais antigas podem manter a barra invertida ou as aspas no resultado.

Isso também se aplica a um `&` que vem de uma variável.
Coloque aspas nessa variável para usar o valor dela como está.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### Aspas e padrões

Coloque aspas duplas em toda a expansão, como você faria com uma variável simples.
O padrão interno ainda funciona como padrão.

Se o padrão vem de uma variável, `*`, `?` e `[...]` no valor da variável agem como curingas.
Coloque aspas nessa variável para corresponder ao valor dela literalmente.
Neste exemplo, o `***` sem aspas corresponde a qualquer texto, então a linha inteira é removida.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### Valores padrão

Essas expansões lidam com uma variável que pode não ter valor.
Uma variável está _não definida_ se nunca recebeu um valor, e _vazia_ se o valor dela é a string vazia, como em `name=""`.

| Expansão          | Se a variável `name` não estiver definida ou estiver vazia |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | expande para `word`                                 |
| `${name:=word}`    | atribui `word` a `name` e depois expande para esse valor      |
| `${name:?message}` | imprime `message` como erro e interrompe o script |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=` não pode atribuir a parâmetros posicionais, então use `:-` com eles.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

Com `:?`, um script que estiver sem um valor para com um erro.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

O `1` logo antes da mensagem é o nome do parâmetro.
O nome do script e o número da linha dependem do seu script.

Também existe `${name:+word}`, que funciona ao contrário: expande para `word` somente se `name` tiver um valor.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

Cada uma delas pode ser escrita sem os dois-pontos: `${name-word}`, `${name=word}`, `${name?message}` e `${name+word}`.
Nesse caso, um valor vazio conta como valor, e somente uma variável não definida é tratada como ausente.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### Alterando maiúsculas e minúsculas

`^^` converte um valor para maiúsculas, e `,,` converte para minúsculas.
Um único `^` ou `,` altera apenas o primeiro caractere.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

A alteração de maiúsculas e minúsculas precisa do bash versão 4.0 ou posterior.
O bash que vem com o macOS é mais antigo.

### Uma expansão por vez

Você não pode aplicar uma dessas formas ao resultado de outra: algo como `${${path##*/}%.*}` é um erro.
Para fazer duas coisas com um valor, use duas etapas.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

O manual do bash descreve essas e outras formas em [Expansão de parâmetros do shell][param-exp].

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
