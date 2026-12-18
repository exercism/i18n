# はじめに

## 配列のマスク

マスクは`logical`配列で、別の配列の要素のうち、マスクが`.true.`になっている要素を選び出します。
配列全体に対する比較を行うと、[配列操作の概念][concept-array-operations]でも見たように、マスクが得られます：

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

`mod`などの組み込み関数の多くは、配列のすべての要素に対して働きます。また、`.and.`、`.or.`、`.not.`はマスクを要素ごとに組み合わせます：

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### `mask`引数

`sum`、`product`、`maxval`、`minval`などの集計関数は、省略可能な`mask`引数を受け取ります。この引数を使うと、マスクが`.true.`になっている要素だけを使用します。
これは`maxloc`で`dim=`と書いたのと同じように、名前を付けて`mask=`と書きます：

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### 要素を選ぶ：`pack`

`pack(array, mask)`は、マスクが`.true.`になっている要素を元の順序で集めた新しい配列を返します：

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

結果のサイズは、マスク内の`.true.`要素の数で、これは`count`で得られます。

### 要素ごとに選ぶ：`merge`と`where`

`merge(tsource, fsource, mask)`は、各要素について、マスクが`.true.`なら`tsource`の要素を、`.false.`なら`fsource`の要素を選びます。
単一の値は、すべての要素でその値として扱われます：

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

`where`文は、配列を変更することで同じ働きをします。マスクが`.true.`になっている要素にだけ代入し、それ以外の要素はそのままにします。

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### 検索：`findloc`

`findloc(array, value, dim=1)`は、`value`と同じ値の最初の要素の位置を返し、該当する要素がなければ`0`を返します。
`maxloc`と同様、`dim=1`を指定すると、単一の`integer`を返します：

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

マスクの中から`.true.`を検索すると、条件を満たす最初の要素が見つかります：

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
