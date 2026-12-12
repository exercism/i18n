# 关于

MoonScript 的**列表推导式**（`[...]`）提供了一种声明式语法，可以用循环和过滤条件构建以 1 为起始下标的序列。

## 语法与形式

每个列表推导式都会为一个或多个 `for` 子句的每次迭代求值一个输出表达式，并把结果收集到一个新的序列中：

- **序列迭代**：`[expr for item in *seq]`（包括 `*seq[2, 4]` 这样的切片范围）。
- **数字范围**：`[expr for i = start, stop]` 或 `[expr for i = start, stop, step]`（包含 `stop`，`step` 默认为 `1`）。
- **过滤**：`[expr for item in *seq when condition]` 会跳过 `condition` 为 `false` 或 `nil` 的那些迭代。

```moonscript
scores = {12, 5, 18, 9, 25}

boosted = [s + 10 for s in *scores]                  -- {22, 15, 28, 19, 35}
high = [s for s in *scores when s >= 10]             -- {12, 18, 25}
countdown = [i for i = 5, 1, -1]                     -- {5, 4, 3, 2, 1}
```

方括号才是让它成为推导式的关键。
没有方括号，语句后面的`for`子句就只是一个单行循环，不会构建表。

```moonscript
print s for s in *scores             -- a loop: prints each score
doubled = [s * 2 for s in *scores]   -- a comprehension: builds a table
```

## 含多个 `for` 的推导式与 `when` 的位置

在一个 `[...]` 里可以串联任意数量的 `for` 子句。
子句从左到右执行，从最外层循环直到最内层循环，而且每个 `for` 子句都可以带上自己的 `when` 守卫：

```moonscript
grid = [{r, c} for r = 1, 3 when r != 2 for c = 1, 2]
-- {{1, 1}, {1, 2}, {3, 1}, {3, 2}}
```

含多个 `for` 的推导式特别适合展平一个由序列构成的序列（`[item for inner in *outer for item in *inner]`），或者从多个序列构造出所有组合。

## 推导式如何编译成 Lua

MoonScript 会把列表推导式编译成一个局部的 `_accum_0` 表和一个 `_len_0` 计数器，放在 Lua 的 `do ... end` 作用域块里，从而避免每次迭代都调用 `table.insert` 带来的开销：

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

如果某次迭代没有 `when` 守卫将它跳过，而输出表达式的求值结果是 `nil`，那么 `_len_0` 仍然会自增，并在序列中留下一个 `nil` 空洞。
请始终用 `when` 过滤掉不需要的项，而不是返回 `nil`。

## track 的风格约定

按照 track 的约定，只要转换或过滤能干净地写进推导式，就优先用列表推导式，而不是对空 `{}` 调用 `table.insert` 的命令式 `for` 循环。
多行的 `for` 循环留给复杂的有状态逻辑，这种情况下推导式会更难读。
