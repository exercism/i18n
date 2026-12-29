# 지침 추가

## Python에서 이 연습 문제를 구현하는 방법

`jigsaw_data(puzzle)`는 퍼즐에 대해 알려진 정보가 담긴 `dict`를 받아서, 위에 나열된 일곱 개의 필드를 모두 담은 `dict`를 반환해야 해요.
가로세로 비율에는 `aspect_ratio` 키를 사용하고, 이 값은 **_실수_**로 표현해요.
입력 `dict`에서 빠진 필드는 생략돼요.

예를 들면 다음과 같아요.

```python
>>> jigsaw_data({"rows": 3, "columns": 4})
{'pieces': 12, 'border': 10, 'inside': 2, 'rows': 3, 'columns': 4, 'aspect_ratio': 1.3333333333333333, 'format': 'landscape'}
```

`dict`의 필드 순서는 상관없어요.
테스트는 가로세로 비율에서 최대 `0.0000001`까지의 절댓값 차이를 허용해요.

## 예외 메시지

제공된 정보가 퍼즐을 하나로 특정하지 못할 때는 **의미 있는 메시지**와 함께 [`ValueError`를 발생시켜야 해요][value-error]:

- 제공된 정보에 맞는 퍼즐이 여러 개라면 `ValueError("Insufficient data")`를 발생시켜요.
- 제공된 정보를 모두 만족하는 퍼즐이 없다면 `ValueError("Contradictory data")`를 발생시켜요.

예를 들어, 퍼즐은 행이 세 개이고 열이 네 개인데 조각이 열세 개일 수는 없어요.

```python
raise ValueError("Contradictory data")
```

테스트는 오류 메시지를 정확히 비교하니, 예상 결과를 꼼꼼히 확인해요.

[value-error]: https://docs.python.org/3/library/exceptions.html#ValueError
