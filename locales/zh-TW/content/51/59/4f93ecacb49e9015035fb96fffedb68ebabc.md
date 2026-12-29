# 說明附錄

## 這個練習在 Python 中的實作方式

`jigsaw_data(puzzle)` 應接受一個包含已知拼圖細節的`dict`，並回傳一個包含上方列出全部 7 個欄位的`dict`。
長寬比請以`aspect_ratio`作為鍵，並以**_浮點數_**表示。
缺少的欄位會從輸入的`dict`中省略。

例如：

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

`dict`中欄位的順序並不重要。
測試允許長寬比的絕對誤差最高為`0.0000001`。

## 例外訊息

當提供的細節無法確定出唯一的拼圖時，你應該[拋出`ValueError`][value-error]，並附上**有意義的訊息**：

- 如果有多個拼圖符合提供的細節，請拋出`ValueError("Insufficient data")`。
- 如果沒有任何拼圖符合所有提供的細節，請拋出`ValueError("Contradictory data")`。

例如，一個拼圖不可能有 3 列、4 欄和 13 塊拼片：

```python
raise ValueError("Contradictory data")
```

測試會檢查確切的錯誤訊息，因此請仔細檢閱預期結果。

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
