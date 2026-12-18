# 簡介

## 陣列遮罩

遮罩是一個`logical`陣列，用來挑出另一個陣列中的某些元素，也就是遮罩為`.true.`的那些元素。
對整個陣列做比較就會得到一個遮罩，就像[陣列操作概念][concept-array-operations]裡的做法：

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

許多內建函式（例如`mod`）也會逐一處理陣列中的每個元素，而`.and.`、`.or.`和`.not.`則會逐一合併遮罩：

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### `mask`引數

像`sum`、`product`、`maxval`和`minval`這類歸約函式都接受一個選用的`mask`引數，讓它們只使用遮罩為`.true.`的元素。
寫法和`maxloc`的`dim=`一樣，要連引數名稱`mask=`一起寫出來：

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### 選取元素：`pack`

`pack(array, mask)`會產生一個新陣列，裡面是遮罩為`.true.`的元素，並保持它們原來的順序：

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

結果的大小就是遮罩中`.true.`元素的數量，用`count`就能得到。

### 逐一選擇：`merge`與`where`

`merge(tsource, fsource, mask)`會針對每個元素做選擇：遮罩為`.true.`時取`tsource`的對應元素，為`.false.`時取`fsource`的對應元素。
單一個值則視為在每個元素上都是那個值：

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

`where`敘述則直接修改陣列來達成同樣的效果：它只會指定遮罩為`.true.`的元素，其他元素維持原樣。

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### 搜尋：`findloc`

`findloc(array, value, dim=1)`會回傳第一個等於`value`的元素所在的位置；如果沒有這樣的元素，就回傳`0`。
和`maxloc`一樣，`dim=1`會讓它回傳單一的`integer`：

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

在遮罩中搜尋`.true.`，就能找出第一個符合條件的元素：

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
