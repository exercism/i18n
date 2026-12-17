# 소개

## 연관 배열

연관 배열은 인덱스로 숫자가 아니라 문자열을 사용해요.
[배열][arrays] 개념에서 설명한 내용은 연관 배열에도 적용되지만, 몇 가지 작은 차이가 있어요.
일반적으로 "인덱스" 대신 "키"라는 용어를 사용해요. 연관 배열은 키를 값에 대응시켜요.

### 연관 배열 선언하기

배열과 달리 연관 배열은 **반드시** 선언해야 해요.
`declare`에는 `-A` 옵션을 사용해요 (함수 안에서는 `local`도 마찬가지예요):

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### 연관 배열 초기화하기

키-값 쌍은 괄호로 묶인 목록 안에 지정해요:

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

이렇게 출력돼요:

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
연관 배열에는 **순서가 없다는 점**을 알아두세요.
~~~~

선언과 초기화를 한 줄에서 함께 할 수 있어요.

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

최신 Bash 버전에서는 초기화에 `(key value key value ...)` 목록을 사용할 수 있어요.

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
이 `(key value ...)` 문법은 복합 할당에서 각각의 단어가 분리되어 있어야 하므로, 다른 배열을 직접 확장하는 방식은 Bash 5.3 이상에서 예상대로 **동작하지 않아요**:

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Bash는 `"${kv[@]}"`를 키와 값이 번갈아 나오도록 나누지 않고, 전체 확장을 빈 값이 연결된 하나의 키로 취급해요 (`kv`가 비어 있으면 `bad array subscript` 오류로 실패해요).
인덱스 배열에서 연관 배열을 채우려면, 인덱스를 두 개씩 반복하면서 각 쌍을 명시적으로 할당해요.
~~~~

### 값에 접근하기

숫자 인덱스 배열에서와 같은 문법으로 원소에 접근해요: `${mymap[$key]}`.

연관 배열의 키는 산술 문맥에서 평가되지 않아요.
일반적인 매개변수 확장 문법(`$`)이 필요해요.

### 키가 존재하는지 확인하기

[숫자 인덱스 배열][arrays]과 마찬가지로 `-v` 검사를 사용해요:

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

이는 없는 키와 값이 빈 문자열인 키를 구분해 줘요.

### 연관 배열에 할당하기

숫자 인덱스 배열과 같은 문법으로 할당해요:

```bash
mymap[$key]="$value"
```

### 키 삭제하기

[배열][arrays] 개념에서 봤듯이 `unset` 명령을 사용해요.

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
작은따옴표는 _셸_이 `$key`를 확장하지 못하게 막아서, `unset`이 `mymap[$key]`라는 문자 그대로를 받도록 해요.
그런 다음 `unset` 명령 자체가 삭제할 원소를 판단할 때 `$key`를 확장해요.
이렇게 하면 공백이나 글롭 문자가 들어 있는 키도 그대로 유지돼요.
~~~~

### 키 개수 세기

키-값 쌍의 개수는 배열의 길이를 구할 때와 같은 문법으로 얻을 수 있어요:

```bash
echo "${#mymap[@]}"
```

### 반복하기

`for value in "${mymap[@]}"` 루프를 사용해 반복할 수 있어요.
하지만 보통은 값과 함께 키도 필요해요.

[배열][arrays] 개념에서 봤던 `"${!mymap[@]}"` 문법을 사용해요.

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

이렇게 출력돼요:

```
second -> bar
first -> foo
third -> baz
```

키에는 순서가 없다는 점을 기억해요.

[arrays]: https://exercism.org/tracks/bash/concepts/arrays
