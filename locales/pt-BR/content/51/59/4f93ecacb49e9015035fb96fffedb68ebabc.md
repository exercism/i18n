# Apêndice das instruções

## Como este exercício é implementado em Python

`jigsaw_data(puzzle)` deve aceitar um `dict` contendo os detalhes conhecidos do quebra-cabeça e retornar um `dict` contendo todos os sete campos listados acima.
Use a chave `aspect_ratio` para a proporção, que é representada como um **_número de ponto flutuante_**.
Campos ausentes serão omitidos do `dict` de entrada.

Por exemplo:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

A ordem dos campos do `dict` não importa.
Os testes permitem uma diferença absoluta de até `0.0000001` na proporção.

## Mensagens de exceção

Você deve [lançar um `ValueError`][value-error] com uma **mensagem significativa** quando os detalhes fornecidos não determinarem um quebra-cabeça único:

- Se mais de um quebra-cabeça se encaixar nos detalhes fornecidos, lance `ValueError("Insufficient data")`.
- Se nenhum quebra-cabeça se encaixar em todos os detalhes fornecidos, lance `ValueError("Contradictory data")`.

Por exemplo, um quebra-cabeça não pode ter três linhas, quatro colunas e treze peças:

```python
raise ValueError("Contradictory data")
```

Os testes vão verificar as mensagens de erro exatas, então revise os resultados esperados com atenção.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
