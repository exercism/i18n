# Appendice alle istruzioni

## Come questo esercizio è implementato in Python

`jigsaw_data(puzzle)` deve accettare un `dict` contenente i dettagli noti del puzzle e restituire un `dict` contenente tutti e sette i campi elencati sopra.
Per il rapporto di aspetto usa la chiave `aspect_ratio`, che è rappresentato come un **_numero in virgola mobile_**.
I campi mancanti saranno omessi dal `dict` di input.

Per esempio:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

L'ordine dei campi del `dict` non ha importanza.
I test ammettono una differenza assoluta fino a `0.0000001` nel rapporto di aspetto.

## Messaggi di eccezione

Quando i dettagli forniti non determinano un puzzle unico, dovresti [sollevare un `ValueError`][value-error] con un **messaggio significativo**:

- Se più di un puzzle corrisponde ai dettagli forniti, solleva `ValueError("Insufficient data")`.
- Se nessun puzzle corrisponde a tutti i dettagli forniti, solleva `ValueError("Contradictory data")`.

Per esempio, un puzzle non può avere tre righe, quattro colonne e tredici pezzi:

```python
raise ValueError("Contradictory data")
```

I test controlleranno i messaggi di errore esatti, quindi controlla attentamente i risultati attesi.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
