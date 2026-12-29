# 指示の補足

## この演習のPythonでの実装

`jigsaw_data(puzzle)`は、パズルについてわかっている情報を含む`dict`を受け取り、上に挙げた7つのフィールドをすべて含む`dict`を返すようにしてください。
アスペクト比には`aspect_ratio`というキーを使います。アスペクト比は**_浮動小数点数_**として表されます。
不足しているフィールドは、入力の`dict`から省略されます。

たとえば：

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

`dict`のフィールドの順序は関係ありません。
テストでは、アスペクト比の差の絶対値が最大`0.0000001`まで許容されます。

## 例外メッセージ

指定された情報からパズルが一意に決まらない場合は、**意味のあるメッセージ**とともに[`ValueError`を発生させてください][value-error]：

- 指定された情報に複数のパズルが当てはまる場合は、`ValueError("Insufficient data")`を発生させてください。
- 指定された情報のすべてに当てはまるパズルがない場合は、`ValueError("Contradictory data")`を発生させてください。

たとえば、3行・4列で13ピースのパズルは存在しません：

```python
raise ValueError("Contradictory data")
```

テストではエラーメッセージが正確に一致するかが確認されるので、期待される結果をよく確認してください。

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
