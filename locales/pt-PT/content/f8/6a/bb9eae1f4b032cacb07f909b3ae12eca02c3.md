# Dicas

## Geral

- Carrega os módulos com `List = require 'pl.List'`, `Set = require 'pl.Set'` e `tablex = require 'pl.tablex'`.
- Consulta a [documentação do Penlight][penlight-docs].

## 1. Escreve o título

- `List` cria uma lista que tem os métodos `slice`, `map` e `join`.
- `slice` recebe a primeira e a última posição, e ambas são incluídas.
- `map` pode usar uma função que recebe o nome de um item.

## 2. Encontra os itens acessíveis

- `filter` mantém os itens para os quais uma função é verdadeira, e `map` produz os nomes.
- A função que dás ao `filter` pode usar o `limit` da tua função.

## 3. Soma os preços

- Usa o `map` para criar uma lista de preços e o `reduce` para os somar.
- Vê o que o `reduce` devolve para uma lista vazia.

## 4. Encontra as tags comuns

- `Set` cria um conjunto a partir de uma lista.
- Um dos operadores de conjuntos dá os valores que estão em ambos.

## 5. Recolhe todas as tags

- Cria um conjunto para cada item e depois combina-os.
- Um dos operadores de conjuntos dá os valores que estão num conjunto ou no outro, e o `reduce` pode combinar os conjuntos.
- Vê o que o `reduce` devolve para uma lista vazia.

## 6. Verifica as tags obrigatórias

- Cria um conjunto com as tags pretendidas e um conjunto com as tags do item.
- Um dos operadores de conjuntos indica se todos os valores do primeiro conjunto estão no segundo.
- Envolve os conjuntos em parênteses, como em `Set(wanted)`, quando a chamada é seguida de um operador.

## 7. Tira uma cópia instantânea

- `tablex.copy` copia apenas o nível superior, e as tabelas lá dentro continuariam a ser partilhadas.
- O `tablex` tem uma função que também copia as tabelas lá dentro.

## 8. Encontra os campos alterados

- Pensa numa forma de obter os nomes dos campos das duas tabelas, incluindo os campos que foram adicionados ou removidos.
- `tablex.keys` dá as chaves de uma tabela como uma `List`.
- `tablex.deepcompare` compara dois valores pelo seu conteúdo, incluindo as tabelas lá dentro.
- Uma `List` tem os métodos `filter` e `sort`, e o `sort` devolve a lista.

## 9. Preenche os valores predefinidos

- `tablex.merge` dá uma nova tabela e não altera as duas tabelas.
- Pensa em qual das duas tabelas tem de vir em último lugar.
- Sem `true` como último argumento, `tablex.merge` dá apenas os campos que estão em ambas as tabelas.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
