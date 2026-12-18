# 介绍

## 数组掩码

*掩码*是一个`logical`数组，用来从另一个数组中挑出一些元素，也就是掩码为`.true.`的那些元素。对整个数组做一次比较就会得到一个掩码，正如[数组操作概念][concept-array-operations]中所示：

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

许多内置函数（例如`mod`）同样会作用于数组的每一个元素，而`.and.`、`.or.`和`.not.`则逐个元素地组合掩码：

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### `mask` 实参

像`sum`、`product`、`maxval`和`minval`这类归约函数接受一个可选的`mask`实参，有了它，这些函数就只使用掩码为`.true.`的那些元素。
写法上要带上它的名字`mask=`，就像`maxloc`要写`dim=`一样：

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### 选取元素：`pack`

`pack(array, mask)`返回一个新数组，其中包含掩码为`.true.`的那些元素，并保持它们原来的顺序：

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

结果的大小就是掩码中`.true.`元素的个数，这个数可以由`count`给出。

### 逐个元素地选择：`merge` 和 `where`

`merge(tsource, fsource, mask)`对每个元素分别做出选择：掩码为`.true.`时取`tsource`中对应的元素，掩码为`.false.`时取`fsource`中对应的元素。
单个值会被当作每个元素位置上都取这个值：

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

`where`语句做的是同一件事，只不过它直接修改数组：只给掩码为`.true.`的元素赋值，其余元素保持不变。

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### 查找：`findloc`

`findloc(array, value, dim=1)`返回第一个等于`value`的元素的位置，如果没有这样的元素则返回`0`。
和`maxloc`一样，`dim=1`会让它返回一个`integer`：

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

在掩码中查找`.true.`，就能找到第一个满足条件的元素：

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
