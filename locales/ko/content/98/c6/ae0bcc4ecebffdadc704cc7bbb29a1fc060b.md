# 인용과 치환

Tcl의 문법 전체는 [**도데칼로그**][dodekalogue]라고 불리는 12개의 규칙으로 이루어져 있어요.
대부분의 언어는 키워드, 연산자, 문자열 리터럴에 대해 각각 별도의 문법 규칙을 사용해요.
그와 달리 Tcl은 모든 스크립트를 단어로 이루어진 명령어로 분석한 뒤, 그 단어들에 인용과 치환을 왼쪽에서 오른쪽으로 한 번만 적용하고, 그 결과로 나온 단어들을 각 명령어에 넘겨요.

## 단어와 인용 경계

기본적으로 공백(스페이스와 탭)은 단어를 구분하고, 줄바꿈이나 세미콜론(`;`)은 명령어를 구분해요.
단어 하나 안에 공백이나 줄바꿈, 세미콜론을 넣고 싶다면 중괄호 `{}`나 큰따옴표 `""`로 감싸야 해요.

Tcl의 중요한 규칙이 하나 있어요. 인용 부호와 중괄호는 단어의 **첫 번째 문자**로 나올 때만 효력을 발휘해요.
`"`나 `{`가 단어 중간에 나오면 Tcl은 그냥 평범한 문자로 취급해요.

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## 중괄호(`{}`): 지연된, 문자 그대로의 그룹화

중괄호는 짝이 맞는 닫는 중괄호까지의 모든 내용을 하나의 단어로 묶어요. 이때 변수 치환, 명령어 치환, 백슬래시 치환은 일어나지 않아요.

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

`{...}` 안에 중첩된 중괄호는 추적되어 값의 일부로 그대로 보존돼요. 프로시저 본문이나 `if` 블록, `expr` 표현식을 중괄호로 감싸는 이유가 바로 여기에 있어요.
Tcl은 `{...}` 안에서도 중괄호의 중첩을 세기 때문에, 중괄호로 감싼 단어 안에서 짝이 맞지 않는 중괄호를 문자 그대로 쓰고 싶다면 백슬래시(`\{` 또는 `\}`)로 이스케이프해야 해요.

"중괄호 안에서는 치환이 일어나지 않는다"는 규칙의 유일한 예외는 **백슬래시-줄바꿈**이에요. 줄 맨 끝에 있는 백슬래시(`\`)를 만나면 Tcl은 그 백슬래시와 줄바꿈, 그리고 다음 줄의 앞쪽 공백과 탭을 하나의 공백으로 바꿔요. 중괄호 안에서도 마찬가지예요.

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## 큰따옴표(`""`): 치환을 동반한 그룹화

큰따옴표는 짝이 맞는 닫는 따옴표까지의 모든 내용을 하나의 단어로 묶어요. 공백과 줄바꿈, 세미콜론도 포함돼요.
중괄호와 달리 큰따옴표 안에서는 변수 치환(`$`), 명령어 치환(`[...]`), 백슬래시 치환(`\`)이 일어나요.

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

정확한 버전 번호는 Tcl 설치 환경에 따라 다를 수 있어요.

## 변수 치환(`$`)

Tcl은 `$`를 만나면 변수 이름을 읽고 그 값을 치환해요.
두 가지 형태가 있어요.

- `$name`: ASCII 문자와 숫자, 밑줄로 이루어진 변수를 읽어요.
- `${name}`: 이름에 `[A-Za-z0-9_]` 밖의 문자가 들어 있는 변수를 읽어요. 또는 이름을 뒤따르는 문자들과 분리해 줘요.

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## 명령어 치환(`[...]`)

대괄호 `[...]`는 중첩된 Tcl 스크립트를 실행하고, 마지막 명령어의 반환값을 대괄호로 묶인 표현식 자리에 치환해요.

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

명령어 치환은 서로 중첩할 수 있고, 새로운 단어 경계를 만들지 않아요.

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

명령어 치환을 단어 하나 전체로 쓰면, 그 결과에 공백이 들어 있더라도 항상 정확히 인자 하나가 돼요.

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## 백슬래시 치환(`\`)

백슬래시 `\`는 다음 문자의 특별한 의미를 없애거나 제어 문자, 유니코드 문자를 만들어요.
자주 쓰는 이스케이프는 다음과 같아요.

- `\$`, `\[`, `\]`, `\"`, `\\`, `\{`, `\}`: 특수 문자를 문자 그대로 표현해요.
- `\n`, `\t`, `\r`, `\a`, `\b`, `\f`, `\v`: 표준 제어 문자예요.
- `\xHH`: 2자리 16진수 문자예요.
- `\uHHHH`와 `\UHHHHHHHH`: 4자리와 8자리 유니코드 코드 포인트예요(Tcl 9에서는 온전한 유니코드 이스케이프를 깔끔하게 지원해요).
- 줄바꿈이 뒤따르는 `\`: 줄 이어짐이에요. 백슬래시와 줄바꿈, 다음 줄의 앞쪽 들여쓰기를 하나의 공백으로 합쳐요.

```tcl
puts "A\tB\nSmile: \u263A"
```

## 단일 패스 평가(재검사 없음)

Tcl은 왼쪽에서 오른쪽으로 **한 번만** 치환을 수행해요.
변수 치환이나 명령어 치환의 결과를 다시 훑으면서 `$`나 `[...]`, 단어를 나누는 문자를 더 찾아내는 일은 없어요.

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

Tcl은 치환된 값을 공백 기준으로 다시 나누지 않기 때문에, 공백이 들어 있는 변수는 명령어에 전달될 때도 하나의 인자로 남아요.

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## 흔한 실수

- **단어 중간에 따옴표나 중괄호 넣기**: `set x hello"world"`는 따옴표를 문자 그대로 남겨요. 단어 전체를 따옴표로 감싸야 해요(`"helloworld"`).
- **큰따옴표 안에서 문자 그대로의 `$`나 `[` 앞에 `\`를 빠뜨리기**: 치환이 필요 없다면 중괄호 `{...}`를 쓰고, `"..."` 안에서는 `\$`와 `\[`로 이스케이프해요.
- **`proc` 본문 안 주석의 짝이 맞지 않는 중괄호**: `proc` 본문은 중괄호로 묶인 단어이기 때문에, `#` 주석 안에 있더라도 짝이 맞지 않는 `{`나 `}`는 이스케이프하지 않으면 구문 분석을 깨뜨려요.

  ~~~~exercism/caution
  자주 하는 실수예요.
  
  대부분의 언어와 달리, Tcl은 중괄호로 묶인 단어의 끝을 찾는 동안에는 주석을 인식하지 않아요.
  중괄호의 개수만 세기 때문에, 주석의 글자도 다른 글자와 똑같이 취급돼요.
  주석은 나중에 본문을 스크립트로 평가할 때에야 비로소 인식돼요.
  주석 안의 짝이 맞는 중괄호는 아무 문제가 없지만, 짝이 맞지 않는 중괄호가 하나라도 있으면 개수가 어긋나요:

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  짝이 맞지 않는 `}`가 있으면 본문이 거기서 일찍 끝나 버려서, 본문으로 쓰려던 나머지 부분이 최상위 명령어로 실행돼요.
  주석 안의 중괄호 짝을 맞추거나 이스케이프(`\{`, `\}`)하면 이 문제를 피할 수 있어요.
  ~~~~
[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
