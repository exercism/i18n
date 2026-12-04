# 불리언

Tcl에서 표준 불리언 결과는 정수 `1`(참)과 `0`(거짓)으로 표현해요.
동시에 Tcl 명령과 표현식은 대소문자를 구분하지 않는 다양한 불리언 문자열을 받아들여요.
Tcl은 첫 검사 후 내부 불리언 표현을 캐시해서 반복 평가가 빠르게 유지돼요.

## 불리언 어휘와 참/거짓 판정

Tcl은 사용하는 명령에 따라 불리언 문맥에서 서로 겹치는 두 가지 값 범주를 인식해요:

| 범주 | 참 값 | 거짓 값 | 허용하는 명령 |
| --- | --- | --- | --- |
| 불리언 리터럴 | `1`, `true`, `yes`, `on` | `0`, `false`, `no`, `off` | `expr`, `if`, `while`, `string is boolean` |
| 임의의 숫자 | 0이 아닌 모든 정수 또는 실수 (`42`, `-1`, `3.14`, `Inf`) | `0`, `0.0`, `-0.0` | `expr`, `if`, `while` (`string is boolean` 제외) |

불리언 단어는 **대소문자를 구분하지 않으며**(`True`, `YES`, `oFf`), Tcl은 불리언 단어의 **모호하지 않은 접두사**도 모두 받아들여요(`t`, `tr`, `y`, `f`, `n`, `of`):

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

한 글자 `"o"`는 `on`과 `off` 사이에서 모호하기 때문에 거부돼요(`expected boolean value but got "o"`).
작성하는 코드에서는 명확성을 위해 표준 `1`/`0` 또는 전체 단어 `true`/`false`를 선호해요. 접두사 일치는 주로 대화형 입력이나 설정 입력을 처리하기 위해 존재해요.

~~~~exercism/note
Tcl은 왜 `yes`/`no`, `on`/`off`, 그리고 축약된 접두사를 불리언으로 받아들일까요?
Tcl은 1988년에 워크스테이션 도구에 내장된 대화형 명령 언어로 시작했기 때문에, 명령 프롬프트에서 타이핑을 줄이기 위해 `yes`/`no`와 접두사 단축형(`y`, `n`, `t`, `f`)이 기본으로 들어갔어요.
`on`과 `off`는 1992년 초기 Tk 개발 중에 X11 리소스 파일(`.Xdefaults`)과 스위치 스타일 위젯 및 채널 옵션에 맞추기 위해 추가됐어요.
~~~~

### `expr`의 따옴표 없는 단어

`expr {...}` 안에서 따옴표로 감싸지 않은 단어는 보통 구문 오류(`invalid bareword`)로 거부되는데, 두 가지 예외가 있어요. 인식된 불리언 단어(모호하지 않은 접두사 포함)와 부동소수점 `Inf`/`NaN`이에요.
덕분에 `true`, `false`, `yes`, `no`, `on`, `off`가 중괄호로 묶인 표현식 안에서 리터럴로 바로 나타날 수 있어요:

```tcl
puts [expr {true && !off}]
# => 1
```

## `expr`의 논리 연산자와 우선순위

`expr`는 세 가지 논리 연산자를 제공하며, 우선순위가 높은 것부터 낮은 순서로 나열하면 다음과 같아요:

| 연산자 | 인수 개수 | 우선순위 | 설명 |
| --- | --- | --- | --- |
| `!` | 단항 접두 | 가장 높음 | 논리 부정(피연산자가 거짓이면 `1`, 참이면 `0`) |
| `&&` | 이항 중위 | 중간 | 단락 평가 논리 AND |
| `\|\|` | 이항 중위 | 가장 낮음 | 단락 평가 논리 OR |

세 연산자는 모두 항상 `1` 또는 `0`을 반환해요:

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### 단락 평가

`&&`와 `||`는 왼쪽 피연산자를 먼저 평가하고, 필요할 때만 오른쪽 피연산자를 평가해요:

- `a && b`에서 `a`가 거짓이면 `expr`은 `b`를 평가하지 않고 즉시 `0`을 반환해요.
- `a || b`에서 `a`가 참이면 `expr`은 `b`를 평가하지 않고 즉시 `1`을 반환해요.

단락 평가를 이용하면 잘못된 입력에서 실패할 표현식을 보호할 수 있어요:

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

`[string is boolean -strict $raw]`가 `0`을 반환하기 때문에, `expr`은 `$raw`를 불리언으로 파싱하려고 시도하지 않아요.

### `bool()`로 값 정규화하기

피연산자가 하나인 `expr`은 피연산자를 변환하지 않고 그대로 반환해요(`expr {"true"}`는 `"true"`로 평가되고, `expr {42}`는 `42`로 평가돼요).
프로시저가 `"yes"`, `"false"` 또는 불리언이 아닌 숫자를 담고 있을 수 있는 변수에서 표준 `1` 또는 `0`을 반환해야 한다면, 그 값을 `bool()`로 감싸거나(`bool()`은 `::tcl::mathfunc::bool`로 해석돼요) `!!`로 두 번 부정해요:

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### 논리 연산자와 비트 연산자

논리 `&&` 및 `||`를 한 글자 비트 연산자인 `&`와 `|`와 혼동하면 안 돼요:

- `&&`와 `||`는 모든 불리언 단어나 숫자를 받아들이고, 단락 평가하며, 항상 `1` 또는 `0`을 반환해요.
- `&`와 `|`는 **정수만** 받아들이고(`"true"`나 `1.5`에서는 실패해요), **양쪽 모두**를 즉시 평가하며, 비트 단위 결과를 계산해요(`expr {2 & 1}`은 `0`이에요. `2`와 `1`이 모두 참으로 간주되는 값인데도요!).

## `string is`로 불리언 문자열 검사하기

예외를 발생시키지 않고 신뢰할 수 없는 텍스트를 검증하려면 `string is` 계열 명령을 사용해요:

- `string is boolean ?-strict? string`: `string`이 유효한 불리언 리터럴이면 `1`, 그렇지 않으면 `0`을 반환해요.
- `string is true ?-strict? string`: `string`이 유효한 참 리터럴(`1`, `true`, `yes`, `on` 또는 모호하지 않은 접두사)이면 `1`을 반환해요.
- `string is false ?-strict? string`: `string`이 유효한 거짓 리터럴(`0`, `false`, `no`, `off` 또는 모호하지 않은 접두사)이면 `1`을 반환해요.

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

기억해야 할 주요 동작은 다음과 같아요:

- **검증할 때는 항상 `-strict`를 전달해요**: 역사적으로 `string is <class> ""`는 빈 문자열에서 `1`을 반환해서, 대화형 양식 필드가 입력되는 동안 빈 상태로 남을 수 있도록 했어요.
  `-strict`를 전달하면 빈 문자열이 `0`을 반환해요.
- **불리언 어휘만 허용해요**: `expr` 및 `bool()`과 달리 `string is boolean`은 `2`, `-1`, `0x1`, `0.0` 같은 일반 정수와 실수를 거부해요.

## 자주 하는 실수

- **`==`로 불리언 비교하기**: `expr {$flag == true}`나 `expr {$flag == 1}`을 작성하면 안 돼요.
  Tcl에서 `==`는 두 피연산자가 모두 숫자일 때만 숫자 비교를 수행하고, 그렇지 않으면 문자열을 비교해요. 그래서 `expr {"true" == 1}`과 `expr {"yes" == "true"}`는 둘 다 `0`으로 평가돼요!
  `expr {bool($flag)}`를 사용하고(부정할 때는 `expr {!$flag}`), 두 불리언이 논리적으로 같은지 비교할 때는 `expr {bool($a) == bool($b)}`를 사용해요.
- **인수가 하나인 `expr {$flag}`가 `1` 또는 `0`을 반환할 것이라고 기대하기**: `$flag`가 `"true"`이면 `expr {$flag}`는 `"true"`를 반환해요.
  `1` 또는 `0`의 반환값이 필요할 때는 `expr {bool($flag)}`를 사용해요.
- **`string is boolean`에서 `-strict` 잊기**: `[string is boolean ""]`는 `1`로 평가되지만, `expr {bool("")}`는 오류를 발생시켜요.
  항상 `string is boolean -strict $val`을 작성해요.
- **`&&` 또는 `||` 대신 `&` 또는 `|` 사용하기**: 단일 `&`와 `|`는 정수 비트 연산자라서 단락 평가도 하지 않고 `"true"` 같은 단어도 받아들이지 않아요.
