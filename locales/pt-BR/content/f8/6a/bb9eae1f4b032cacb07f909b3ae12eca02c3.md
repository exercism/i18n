# Dicas

## Geral

- Carregue os módulos com `List = require 'pl.List'`, `Set = require 'pl.Set'` e `tablex = require 'pl.tablex'`.
- Consulte a [documentação do Penlight][penlight-docs].

## 1. Escreva a manchete

- `List` cria uma lista que tem os métodos `slice`, `map` e `join`.
- `slice` recebe a primeira e a última posição, e as duas são incluídas.
- `map` pode usar uma função que recebe o nome de um item.

## 2. Encontre os itens que cabem no orçamento

- `filter` mantém os itens para os quais uma função é verdadeira, e `map` cria os nomes.
- A função que você passa para `filter` pode usar o `limit` da sua função.

## 3. Some os preços

- Use `map` para criar uma lista de preços e `reduce` para somá-los.
- Veja o que `reduce` retorna para uma lista vazia.

## 4. Encontre as tags em comum

- `Set` cria um conjunto a partir de uma lista.
- Um dos operadores de conjuntos retorna os valores que estão nos dois.

## 5. Reúna todas as tags

- Crie um conjunto para cada item e depois combine os conjuntos.
- Um dos operadores de conjuntos retorna os valores que estão em um conjunto ou no outro, e `reduce` pode combinar os conjuntos.
- Veja o que `reduce` retorna para uma lista vazia.

## 6. Verifique as tags obrigatórias

- Crie um conjunto com as tags desejadas e um conjunto com as tags do item.
- Um dos operadores de conjuntos indica se todos os valores do primeiro conjunto estão no segundo.
- Coloque os conjuntos entre parênteses, como em `Set(wanted)`, quando a chamada é seguida por um operador.

## 7. Faça um snapshot

- `tablex.copy` copia apenas o nível superior, e as tabelas internas continuariam compartilhadas.
- `tablex` tem uma função que copia também as tabelas internas.

## 8. Encontre os campos alterados

- Pense em uma forma de obter os nomes dos campos das duas tabelas, incluindo os campos que foram adicionados ou removidos.
- `tablex.keys` retorna as chaves de uma tabela como uma `List`.
- `tablex.deepcompare` compara dois valores pelo conteúdo, incluindo as tabelas internas.
- Uma `List` tem os métodos `filter` e `sort`, e `sort` retorna a lista.

## 9. Preencha os valores padrão

- `tablex.merge` cria uma tabela nova e não altera as duas tabelas.
- Pense em qual das duas tabelas precisa vir por último.
- Sem `true` como último argumento, `tablex.merge` retorna apenas os campos que estão nas duas tabelas.

[penlight-docs]: https://lunarmodules.github.io/Penlight/
