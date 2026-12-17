# Introdução

## Arrays associativos

Os arrays associativos usam strings como índices, não números.
Tudo o que é descrito no conceito [Arrays][arrays] aplica-se aos arrays associativos, mas com algumas pequenas diferenças.
Em geral, usamos o termo «chave» e não «índice»: os arrays associativos associam chaves a valores.

### Declarar um array associativo

Ao contrário dos arrays, os arrays associativos **têm de ser declarados**.
Usa a opção `-A` de `declare` (ou de `local` dentro de uma função):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### Inicializar um array associativo

Os pares chave-valor são indicados na lista entre parênteses:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

Isto mostra:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
Tem em atenção que os arrays associativos **não têm ordem**.
~~~~

A declaração e a inicialização podem ser feitas numa única linha.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

Nas versões recentes do Bash, a inicialização pode usar uma lista `(key value key value ...)`.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
Esta sintaxe `(key value ...)` exige palavras separadas na atribuição composta, por isso expandir outro array diretamente **não** funciona como esperado no Bash 5.3+:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Em vez de dividir `"${kv[@]}"` em chaves e valores alternados, o Bash trata toda a expansão como uma única chave com um valor vazio (e falha com `bad array subscript` se `kv` estiver vazio).
Para preencher um array associativo a partir de um array indexado, percorre os seus índices de dois em dois e atribui cada par explicitamente.
~~~~

### Aceder a valores

Para aceder aos elementos usa-se a mesma sintaxe dos arrays indexados numericamente: `${mymap[$key]}`.

As chaves de um array associativo não são avaliadas num contexto aritmético.
É necessária a sintaxe habitual de expansão de parâmetros (o `$`).

### Verificar se uma chave existe

Usa o teste `-v`, tal como nos [arrays indexados numericamente][arrays]:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

Isto distingue uma chave em falta de uma chave cujo valor é uma string vazia.

### Atribuir valores a um array associativo

A atribuição usa a mesma sintaxe dos arrays indexados numericamente:

```bash
mymap[$key]="$value"
```

### Remover uma chave

Usa o comando `unset`, como viste no conceito [Arrays][arrays].

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
As aspas simples impedem que a _shell_ expanda `$key`, por isso `unset` recebe o texto literal `mymap[$key]`.
O próprio comando `unset` expande depois `$key` quando determina qual é o elemento a remover.
Isto também mantém intacta uma chave que contenha espaços ou caracteres de glob.
~~~~

### Contar as chaves

O número de pares chave-valor obtém-se com a mesma sintaxe do comprimento de um array:

```bash
echo "${#mymap[@]}"
```

### Iterar

Podes usar um ciclo `for value in "${mymap[@]}"` para iterar.
No entanto, normalmente também queres a chave associada ao valor.

Usa a sintaxe `"${!mymap[@]}"` que vimos no conceito [Arrays][arrays].

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

Isto mostra

```
second -> bar
first -> foo
third -> baz
```

Lembra-te de que as chaves não têm ordem.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
