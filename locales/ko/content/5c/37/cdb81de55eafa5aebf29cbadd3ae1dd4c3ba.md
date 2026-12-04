# 배열 순회

Tcl은 배열 순회를 `foreach`, `lmap`, `lfilter`가 함께 쓰는 일반적이고 조합 가능한 패턴으로 다뤄요. 숫자 범위를 만들어 주는 `lseq`까지 더하면, 이런 명령들을 가지고 인덱스 카운터를 직접 관리하거나 값을 바꿔 가며 누적하는 변수를 두지 않고도 배열을 만들고, 변환하고, 걸러내고, 순회할 수 있어요.

## 변수 여러 개를 쓰는 `foreach`

일반적인 형태에서 `foreach`는 루프 본문 앞에 변수 목록과 값 목록의 쌍을 하나 이상 받아요:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

배열이 키-값 쌍, 좌표, 평면적인 표처럼 묶인 레코드를 순서대로 담고 있을 때는 변수 이름을 중괄호로 묶은 목록을 `varlist1`로 넘겨요:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

배열의 길이가 변수 개수의 정확한 배수가 아니면, 마지막 반복에서 남는 변수에는 `""`가 설정돼요:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## 배열 여러 개를 순회하는 `foreach`

배열 두 개 이상을 나란히 함께 순회하려면 본문 앞에 변수 목록과 값 목록 인자를 번갈아 넘겨요:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

루프는 가장 긴 배열이 필요로 하는 만큼 반복돼요. 더 짧은 배열은 원소가 다 떨어지면 `""`를 내놓아요. 변수 여러 개로 풀어내기와 배열 여러 개 순회를 `foreach` 한 번으로 함께 쓸 수도 있어요:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## `lmap`으로 배열 변환하기

`lmap`은 `foreach`와 같은 문법 형태를 쓰지만, 각 반복에서 본문이 낸 결과를 담은 새 배열을 반환해요:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

`lmap` 안에서 `continue`를 쓰면 그 반복에서는 원소를 추가하지 않고 넘어가고, `break`는 지금까지 모은 원소를 반환하면서 루프를 일찍 빠져나와요:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

빈 배열을 만들어 두고 `foreach` 안에서 `lappend`를 호출하는 방식보다는 `lmap`을 쓰는 편이 좋아요. `lmap`은 값 기반이라 입력 배열을 바꾸지 않는다는 점도 기억해 두세요.

## `lfilter`로 배열 걸러내기 (Tcl 9.1)

`lfilter`는 Tcl 9.1에서 도입됐고, 루프 문법 형태가 같아요:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

각 반복마다 `body`를 평가하고, 스크립트가 불리언 참 값을 반환하는 원소를 남겨요:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### `lfilter`의 핵심 포인트

- **본문은 `expr` 표현식이 아니라 Tcl 스크립트예요**: `{$n > 3}`가 아니라 `{expr {$n > 3}}`라고 써야 해요.
  `{$n > 3}`처럼 표현식만 그대로 쓰면 치환된 숫자를 명령 이름으로 실행하려다가 실패해요.
- **변수 여러 개, 배열 여러 개일 때의 수집**: `lfilter`가 변수 여러 개나 배열 여러 개를 쓸 때는 **첫 번째 변수 목록의 첫 번째 변수** 값만 결과에 모여요:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue`와 `break`**: `lmap`에서와 마찬가지로 `continue`는 현재 원소를 (남기지 않고) 건너뛰고, `break`는 반복을 일찍 멈추고 지금까지 모은 원소를 반환해요.

## `lseq`로 수열 만들기 (Tcl 9.0)

`lseq`는 Tcl 9.0에서 도입됐고, `for` 루프 없이 숫자(정수나 실숫값) 배열을 만들어 줘요:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

`by`로 간격을 지정하거나 `count`로 원소 개수를 고정할 수도 있어요:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### `lseq`에서 자주 하는 실수

- **방향과 간격의 부호**: `lseq 5 to 1`은 자동으로 `-1`씩 움직이지만, 끝 값에서 멀어지는 부호의 `by` 간격을 직접 지정하면(예: `lseq 1 to 5 by -1`) `lseq`는 빈 배열 `{}`을 반환해요.
- **`from` 키워드는 없어요**: `lseq`는 첫 번째 인자로 `start`를 바로 받아요(`lseq from 1 to 5`가 아니라 `lseq 1 to 5`).
- **부동소수점 반올림**: 모든 IEEE 754 부동소수점 연산에서 그렇듯, 소수 간격은 작은 반올림 오차를 쌓을 수 있어요. 정확한 소수 값이 필요하면 정수 `lseq`를 만든 뒤 `lmap` 안에서 스케일을 조정하는 편이 좋아요.
