# Introdução

## Arrays associativos

Arrays associativos usam strings como índices, não números.
Tudo o que foi descrito no conceito [Arrays][arrays] vale para os arrays associativos, mas com algumas pequenas diferenças.
Em geral, usamos o termo "chave" e não "índice": arrays associativos mapeiam chaves para valores.

### Declarando um array associativo

Diferente dos arrays, os arrays associativos **precisam** ser declarados.
Use a opção `-A` de `declare` (ou de `local`, dentro de uma função):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Inicializando um array associativo

Os pares de chave e valor são especificados dentro da lista entre parênteses:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Isso gera a seguinte saída:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Lembre que os arrays associativos **não têm ordem**.
~~~~

A declaração e a inicialização podem acontecer em uma única linha.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

Em versões recentes do Bash, a inicialização pode usar uma lista `(key value key value ...)`.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Essa sintaxe `(key value ...)` exige palavras separadas na atribuição composta, então expandir outro array diretamente **não** funciona como esperado no Bash 5.3+:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Em vez de dividir `"${kv[@]}"` em chaves e valores alternados, o Bash trata toda a expansão como uma única chave com valor vazio (e falha com `bad array subscript` se `kv` estiver vazio).
Para preencher um array associativo a partir de um array indexado, itere sobre os índices de dois em dois e atribua cada par explicitamente.
~~~~

### Acessando valores

A mesma sintaxe usada nos arrays indexados numericamente serve para acessar elementos: `${mymap[$key]}`.

As chaves de um array associativo não são avaliadas em contexto aritmético.
É necessária a sintaxe habitual de expansão de parâmetros (o `$`).

### Verificando se uma chave existe

Use o teste `-v`, de forma semelhante aos [arrays indexados numericamente][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

Isso distingue uma chave ausente de uma chave cujo valor é uma string vazia.

### Atribuindo a um array associativo

A atribuição usa a mesma sintaxe dos arrays indexados numericamente:

```bash
mymap[$key]="$value"
```

### Removendo uma chave

Use o comando `unset`, como você viu no conceito [Arrays][arrays].

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
As aspas simples impedem que o _shell_ expanda `$key`, então o `unset` recebe o texto literal `mymap[$key]`.
O próprio comando `unset` expande `$key` depois, quando descobre qual elemento deve remover.
Isso também mantém intacta uma chave que contenha espaços ou caracteres de glob.
~~~~

### Contando as chaves

O número de pares de chave e valor é obtido com a mesma sintaxe usada para o comprimento de um array:

```bash
echo "${#mymap[@]}"
```

### Iterando

Você pode usar um laço `for value in "${mymap[@]}"` para iterar.
Mas normalmente você também quer a chave junto com o valor.

Use a sintaxe `"${!mymap[@]}"` que vimos no conceito [Arrays][arrays].

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Isso gera a seguinte saída

```
second -> bar
first -> foo
third -> baz
```

Lembre-se de que as chaves não têm ordem.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
