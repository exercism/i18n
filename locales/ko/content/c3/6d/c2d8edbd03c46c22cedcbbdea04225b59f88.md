# 람다와 `apply`

Tcl에서는 짧은 변환이나 비교를 위해 항상 이름이 있는 `proc`을 정의할 필요는 없어요. 익명 함수(**람다**)를 배열로 표현하고 `apply`로 호출할 수 있어요.

## 람다 정의하고 호출하기 (`apply`)

람다는 `{argList body}` 형태의 두 원소짜리 배열이고, `apply lambda ?arg ...?`는 주어진 인자와 함께 이 람다를 실행해요.

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

`proc`과 마찬가지로 `argList`도 여러 매개변수, 기본값(`{x {step 1}}`), 가변 인자인 `args`를 지원해요.

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## `lmap`, `lfilter`, `lsort -command`와 함께 람다 사용하기

람다는 그저 배열 값이기 때문에 변수에 저장할 수도, 프로시저에 넘길 수도, `lmap`이나 `lfilter` 안에서 적용할 수도 있어요.

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

목록을 원하는 순서로 정렬하려면 `lsort`는 `-command cmdPrefix` 옵션을 받아요.
**명령 접두사**는 명령과 앞에 오는 인자들로, `lsort`가 여기에 비교할 두 원소를 추가 인자로 붙여요.
비교 명령은 첫 번째 원소가 두 번째보다 앞서면 음의 정수를, 두 원소가 같으면 `0`을, 첫 번째가 뒤에 오면 양의 정수를 반환해야 해요.

람다로 정렬하려면 `[list apply $cmp]`를 명령 접두사로 넘겨요:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

`[list apply $byScoreDesc]`가 문자열 보간 없이 두 원소짜리 명령 접두사를 안전하게 만든다는 점을 눈여겨봐요.
