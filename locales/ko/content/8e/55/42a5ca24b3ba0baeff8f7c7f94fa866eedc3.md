# 소개

선형대수는 벡터와 행렬을 다루는 수학이고, Fortran에는 가장 자주 쓰이는 연산을 위한 내장 함수가 있어요.

## 벡터

평면 위의 점이나 방향처럼 벡터는 1차원 배열이고, 보통 `double precision`형이에요.
벡터를 더하거나 벡터에 숫자를 곱하는 연산은 [배열 연산 개념][concept-array-operations]에서처럼 원소별로 이루어져요:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product`와 `norm2`

`dot_product`는 크기가 같은 두 벡터를 원소별로 곱한 뒤 그 결과를 모두 더해요:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

길이가 1인 두 벡터의 내적은 두 벡터가 같은 방향을 가리키면 1, 직각이면 0, 반대 방향을 가리키면 -1이에요.

`norm2`는 벡터의 길이, 즉 각 원소의 제곱을 모두 더한 값의 제곱근을 구해요.
벡터를 자기 길이로 나누면 같은 방향을 가리키는 길이 1의 벡터가 되는데, 이것을 벡터를 *정규화*한다고 해요:

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

`sum`처럼 `norm2`도 `dim` 인자를 받아요. 그래서 `norm2(m, dim=1)`은 행렬 `m`의 각 열의 길이를 구해요.

## 행렬 곱셈: `matmul`

`a * b`는 두 행렬을 원소별로 곱하는 것으로, 행렬 곱이 아니에요.
`matmul(a, b)`는 결과의 각 원소가 `a`의 행과 `b`의 열의 내적이에요.
따라서 `a`의 열 개수는 `b`의 행 개수와 같아야 하고, 결과는 `a`의 행과 `b`의 열을 가져요:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

줄 끝의 `&`는 문이 다음 줄로 이어진다는 뜻이에요.

`matmul`은 행렬에 벡터를 곱할 수도 있는데, 이때 벡터를 열로 취급해요:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## 회전

*회전 행렬*을 곱하면 평면 위의 벡터가 원점을 중심으로 회전해요.
다음 행렬은 벡터를 각도 θ만큼 반시계 방향으로 회전시켜요:

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin`과 `cos`는 각도를 *라디안*으로 받아요. 한 바퀴는 2π 라디안이고, 직각은 π/2예요.
Fortran에는 π를 나타내는 상수가 없지만, 코사인의 역함수인 `acos`로 구할 수 있어요. 코사인이 -1인 각도가 바로 π이기 때문이에요.
`parameter` 상수는 이런 내장 함수로 계산할 수 있어요:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## 결과 비교

[숫자 개념][concept-numbers]에서 설명하듯이, `double precision`으로 계산한 결과는 `cos(pi / 2)`에서 보듯이 정확한 값이 되는 경우가 거의 없어요.
그래서 `==` 대신 허용 오차를 두고 비교해요:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
