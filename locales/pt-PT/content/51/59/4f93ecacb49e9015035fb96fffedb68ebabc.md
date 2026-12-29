# Apêndice às instruções

## Como este exercício é implementado em Python

`jigsaw_data(puzzle)` deve aceitar um `dict` com os detalhes conhecidos do puzzle e devolver um `dict` com todos os sete campos listados acima.
Usa a chave `aspect_ratio` para a proporção, que é representada como um **_número de vírgula flutuante_**.
Os campos em falta são omitidos do `dict` recebido.

Por exemplo:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

A ordem dos campos do `dict` não importa.
Os testes permitem uma diferença absoluta de até `0.0000001` na proporção.

## Mensagens de exceção

Deves [lançar um `ValueError`][value-error] com uma **mensagem significativa** quando os detalhes fornecidos não determinarem um puzzle único:

- Se mais de um puzzle corresponder aos detalhes fornecidos, lança `ValueError("Insufficient data")`.
- Se nenhum puzzle corresponder a todos os detalhes fornecidos, lança `ValueError("Contradictory data")`.

Por exemplo, um puzzle não pode ter três linhas, quatro colunas e treze peças:

```python
raise ValueError("Contradictory data")
```

Os testes vão verificar as mensagens de erro exatas, por isso revê os resultados esperados com atenção.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
