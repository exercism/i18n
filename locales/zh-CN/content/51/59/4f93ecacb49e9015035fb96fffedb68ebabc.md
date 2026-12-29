# 说明补充

## 本练习在 Python 中的实现方式

`jigsaw_data(puzzle)` 应当接受一个包含已知拼图细节的`dict`，并返回一个包含上面列出的全部七个字段的`dict`。
宽高比使用键`aspect_ratio`，其值为一个**_浮点数_**。
缺失的字段会从输入的`dict`中省略。

例如：

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

`dict`中字段的顺序无关紧要。
测试允许宽高比的绝对误差不超过`0.0000001`。

## 异常消息

当提供的细节无法确定唯一一个拼图时，你应当[抛出 `ValueError`][value-error]，并附上**有意义的错误消息**：

- 如果有不止一个拼图符合提供的细节，就抛出 `ValueError("Insufficient data")`。
- 如果没有拼图能符合提供的全部细节，就抛出 `ValueError("Contradictory data")`。

例如，一个拼图不可能有三行、四列，却有十三块：

```python
raise ValueError("Contradictory data")
```

测试会检查确切的错误消息，所以请仔细查看预期结果。

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
