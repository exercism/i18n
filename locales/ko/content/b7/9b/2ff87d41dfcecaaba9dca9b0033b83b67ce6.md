# 소개

## 배열 마스크

*마스크*는 다른 배열에서 일부 원소를 골라내는 `logical` 배열이에요. 바로 마스크가 `.true.`인 원소들이죠. 배열 전체에 비교 연산을 하면 [배열 연산 개념][concept-array-operations]에서처럼 마스크가 나와요:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

`mod` 같은 많은 내장 함수도 배열의 모든 원소에 대해 동작하고, `.and.`, `.or.`, `.not.`은 마스크를 원소별로 결합해요:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### `mask` 인자

`sum`, `product`, `maxval`, `minval`처럼 배열의 값들을 하나로 줄이는 함수들은 선택적인 `mask` 인자를 받아요. 이 인자를 주면 마스크가 `.true.`인 원소만 사용해요. `maxloc`에서 `dim=`을 사용했던 것과 같은 방식으로, 이름을 붙여 `mask=`로 써요:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### 원소 고르기: `pack`

`pack(array, mask)`는 마스크가 `.true.`인 원소들을 원래 순서대로 담은 새 배열을 반환해요:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

결과의 크기는 마스크에서 `.true.`인 원소의 개수이고, 이 개수는 `count`로 구할 수 있어요.

### 원소별로 고르기: `merge`와 `where`

`merge(tsource, fsource, mask)`는 각 위치에서 마스크가 `.true.`이면 `tsource`의 원소를, `.false.`이면 `fsource`의 원소를 골라요. 단일 값은 모든 원소에서 그 값으로 취급돼요:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

`where`문은 배열을 바꾸는 방식으로 같은 일을 해요. 마스크가 `.true.`인 원소에만 값을 대입하고, 나머지는 그대로 둬요.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### 찾기: `findloc`

`findloc(array, value, dim=1)`는 `value`와 같은 첫 번째 원소의 위치를 반환하고, 없으면 `0`을 반환해요. `maxloc`에서처럼 `dim=1`을 지정하면 단일 `integer`를 반환해요:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

마스크에서 `.true.`를 찾으면 조건을 만족하는 첫 번째 원소를 찾을 수 있어요:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
