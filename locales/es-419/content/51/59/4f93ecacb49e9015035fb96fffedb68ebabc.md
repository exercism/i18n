# Apéndice de instrucciones

## Cómo se implementa este ejercicio en Python

`jigsaw_data(puzzle)` debe aceptar un `dict` con los datos conocidos del rompecabezas y devolver un `dict` con los siete campos enumerados arriba.
Usa la clave `aspect_ratio` para la relación de aspecto, que se representa como un **_número de punto flotante_**.
Los campos que falten se omitirán del `dict` que recibes como argumento.

Por ejemplo:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

El orden de los campos del `dict` no importa.
Las pruebas permiten una diferencia absoluta de hasta `0.0000001` en la relación de aspecto.

## Mensajes de excepción

Debes [lanzar un `ValueError`][value-error] con un **mensaje significativo** cuando los datos proporcionados no determinan un rompecabezas único:

- Si más de un rompecabezas encaja con los datos proporcionados, lanza `ValueError("Insufficient data")`.
- Si ningún rompecabezas encaja con todos los datos proporcionados, lanza `ValueError("Contradictory data")`.

Por ejemplo, un rompecabezas no puede tener tres filas, cuatro columnas y trece piezas:

```python
raise ValueError("Contradictory data")
```

Las pruebas verificarán los mensajes de error exactos, así que revisa con cuidado los resultados esperados.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
