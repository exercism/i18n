# 개요

MoonScript의 **리스트 컴프리헨션**(`[...]`)은 루프와 필터로부터 1부터 시작하는 시퀀스 테이블을 만드는 선언형 문법을 제공해요.

## 문법과 형태

모든 리스트 컴프리헨션은 하나 이상의 `for` 절을 반복할 때마다 출력 표현식을 평가하고, 그 결과를 새로운 시퀀스에 모아요.

- **시퀀스 순회**: `[expr for item in *seq]` (`*seq[2, 4]`처럼 잘라 낸 범위도 포함해요).
- **숫자 범위**: `[expr for i = start, stop]` 또는 `[expr for i = start, stop, step]` (`stop`을 포함하고, `step`의 기본값은 `1`이에요).
- **필터링**: `[expr for item in *seq when condition]`는 `condition`이 `false`이거나 `nil`인 반복을 건너뛰어요.

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

대괄호가 있어야 컴프리헨션이 돼요.
대괄호가 없으면 문 뒤에 오는 `for` 절은 테이블을 만들지 않는 한 줄짜리 루프예요.

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## `for`가 여러 개인 컴프리헨션과 `when`의 위치

`[...]` 하나 안에 원하는 만큼 `for` 절을 이어 붙일 수 있어요.
절은 가장 바깥쪽 루프에서 가장 안쪽 루프로, 왼쪽에서 오른쪽 순서로 실행되고, 각 `for` 절에는 저마다 `when` 가드를 붙일 수 있어요.

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

`for`가 여러 개인 컴프리헨션은 시퀀스의 시퀀스를 평탄하게 만들거나(`[item for inner in *outer for item in *inner]`), 여러 시퀀스로 가능한 모든 조합을 만들 때 특히 편리해요.

## 컴프리헨션이 Lua로 컴파일되는 방식

MoonScript는 리스트 컴프리헨션을 Lua의 `do ... end` 스코프 블록 안에 있는 지역 `_accum_0` 테이블과 `_len_0` 카운터로 컴파일해서, 반복할 때마다 `table.insert`를 호출하는 오버헤드를 피해요.

```lua
-- doubled = [n * 2 for n in *nums]
local doubled
do
  local _accum_0 = { }
  local _len_0 = 1
  for _index_0 = 1, #nums do
    local n = nums[_index_0]
    _accum_0[_len_0] = n * 2
    _len_0 = _len_0 + 1
  end
  doubled = _accum_0
end
```

`when` 가드가 건너뛰지 않는 반복에서 출력 표현식이 `nil`로 평가되면, `_len_0`은 그대로 증가해서 시퀀스에 `nil` 구멍을 만들어요.
원하지 않는 항목은 `nil`을 반환하는 대신 항상 `when`으로 걸러내세요.

## 트랙 스타일 관례

트랙 관례상, 변환이나 필터가 컴프리헨션에 깔끔하게 들어맞는다면 빈 `{}`에 `table.insert`를 호출하는 명령형 `for`문보다 리스트 컴프리헨션을 선호해요.
여러 줄짜리 `for`문은 컴프리헨션으로 쓰면 오히려 읽기 어려운 복잡한 상태 기반 로직에 남겨 두세요.
