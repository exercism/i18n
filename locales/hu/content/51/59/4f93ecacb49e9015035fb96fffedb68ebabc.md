# Kiegészítő utasítások

## Hogyan valósul meg ez a feladat Pythonban

A `jigsaw_data(puzzle)` fogadjon el egy `dict`-et, amely az ismert kirakóadatokat tartalmazza, és adjon vissza egy `dict`-et, amely a fent felsorolt mind a hét mezőt tartalmazza.
A képarányt, amelyet **_lebegőpontos szám_**ként ábrázolunk, az `aspect_ratio` kulccsal add meg.
A hiányzó mezőket kihagyjuk a bemeneti `dict`-ből.

Például:

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

A `dict` mezőinek sorrendje nem számít.
A tesztek a képarányban legfeljebb `0.0000001` abszolút eltérést engednek meg.

## Kivételüzenetek

Ha a megadott adatok nem határoznak meg egyetlen kirakót sem, [dobj egy `ValueError`-t][value-error] **érthető üzenettel**:

- Ha több kirakó is illeszkedik a megadott adatokhoz, dobj egy `ValueError("Insufficient data")` kivételt.
- Ha egyetlen kirakó sem illeszkedik az összes megadott adathoz, dobj egy `ValueError("Contradictory data")` kivételt.

Például egy kirakónak nem lehet három sora, négy oszlopa és tizenhárom darabja:

```python
raise ValueError("Contradictory data")
```

A tesztek a pontos hibaüzeneteket ellenőrzik, ezért figyelmesen nézd át a várt eredményeket.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
