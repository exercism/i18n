# 소개

## 매개변수 확장

_매개변수 확장_은 bash가 `$name`을 값으로 바꿀 때 일어나는 일이에요.
중괄호를 붙여 `${name...}`처럼 쓰면 값을 꺼내는 과정에서 값을 바꿀 수도 있어요.

파일 이름을 담은 변수가 있다고 생각해 봐요. 예를 들어 `/home/alice/report.txt`에서 파일 이름 부분인 `report.txt`만 원한다고 해봐요.
아니면 백업을 만들기 위해 `.txt`를 `.bak`로 바꾸고 싶을 수도 있고요.
스크립트에 인자가 없을 때 기본값을 쓰고 싶을 수도 있어요.
문자열을 바꾸려고 다른 프로그램을 쓸 수도 있지만, bash는 매개변수 확장의 일부로 이 모든 것을 스스로 할 수 있어요.

이 중 일부는 [변수][variables] 섹션에서 이미 본 것일 수도 있어요.

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

대부분의 매개변수 확장은 변수 자체를 건드리지 않아요.
확장이 만들어 내는 결과에만 영향을 주죠.
결과를 유지하려면 변수에 할당해요.

이런 형식은 대부분 위치 매개변수에도 쓸 수 있어요. 예를 들어 `${1%.txt}`처럼요.

### 길이

`${#name}`은 값에 들어 있는 문자의 개수예요.
인자의 개수인 `$#`와는 달라요.

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
무엇을 문자 하나로 세는지는 시스템의 언어 설정인 _로캘_에 따라 달라요.
UTF-8 로캘에서는 `é`가 문자 하나예요.
`C` 로캘에서는 bash가 바이트를 세기 때문에 `é`가 두 바이트를 차지해요.

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

깃발 이모지처럼 문자 하나처럼 보이는 기호도 사실은 여러 문자가 합쳐진 것이고, 각각을 따로 세요.
부분 문자열 확장도 같은 방식으로 세요.
~~~~

### 부분 문자열

`${name:offset:length}`는 `name`에 저장된 값에서 `offset` 위치부터 `length`개의 문자를 가져와요.
첫 번째 문자의 위치는 0이에요.
길이를 생략하면 끝까지 전부 가져와요.

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

음수 오프셋은 값의 끝에서부터 세요.
오프셋이 양수든 음수든 값의 범위를 넘어가면 결과는 비어 있어요.
`:-`는 아래에서 보겠지만 다른 뜻이므로 빼기 기호 앞에 공백을 넣어요.

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### 접두사 또는 접미사 제거

이 확장들은 값의 한쪽 끝에서 패턴과 일치하는 텍스트를 제거해요.
패턴은 [파일 이름 확장][glob]에서 보고 [조건문][conditionals]에서 사용한 글롭 패턴인 `*`, `?`, `[...]`예요.
여기서는 파일 이름이 아니라 값과 일치하는지 비교해요.

| 확장               | 제거하는 것                     |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | 시작 부분에서 가장 짧게 일치하는 부분 |
| `${name##pattern}` | 시작 부분에서 가장 길게 일치하는 부분  |
| `${name%pattern}`  | 끝 부분에서 가장 짧게 일치하는 부분   |
| `${name%%pattern}` | 끝 부분에서 가장 길게 일치하는 부분    |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

어느 것이 어느 쪽인지 기억해 보세요. 미국식 키보드에서 `#`은 `%`의 왼쪽에 있고, `#`은 값의 왼쪽 끝에서 동작해요.
기호를 두 번 쓰면 더 많이 제거해요.

패턴은 값의 바로 시작 부분(또는 바로 끝 부분)과 일치해야 해요.
그렇지 않으면 아무것도 제거되지 않아요.

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

이 확장들을 사용해 경로에서 디렉터리나 확장자를 얻을 수 있어요.

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

값에 `/`가 없거나 `.`이 없으면 패턴이 일치하지 않아서 값 전체를 그대로 돌려받아요.

흔히 쓰는 방법은 값을 구분자에서 나누는 거예요.

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

할당의 오른쪽에는 따옴표가 필요 없어요. bash는 그곳에서 값을 단어로 나누지 않기 때문이에요.
값에 `=`가 없으면 아무것도 제거되지 않고, `key`와 `value` 모두 전체 문자열을 가지게 돼요.

### 검색과 바꾸기

`${name/pattern/replacement}`는 패턴과 일치하는 첫 부분을 바꿔요.
`${name//pattern/replacement}`는 일치하는 모든 부분을 바꿔요.
검색과 바꾸기는 _탐욕적_이에요. 각 일치는 가능한 한 길게 잡혀요.

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

바꿀 문자열을 생략하면 일치하는 부분이 제거돼요.

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

패턴을 `#`으로 시작하면 값의 시작 부분에서만 일치하고, `%`로 시작하면 끝 부분에서만 일치해요.

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

`/`와 일치시키려면 앞에 백슬래시를 넣어요.
백슬래시를 쓰면 `*`나 `?`도 문자 그대로 일치시킬 수 있어요.
검색과 바꾸기에서 패턴의 시작 부분에 있는 문자 그대로의 `#`이나 `%`와 일치시키려면 `\#` 또는 `\%`라고 써요.

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
bash 5.2 이상에서는 확장 전체가 큰따옴표 안에 있어도 바꿀 문자열의 `&`가 일치한 텍스트를 나타내요.

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

그냥 `&`를 얻으려면 앞에 백슬래시를 넣어요.
이 참고의 조언과 예제는 bash 5.2 이상에 해당해요. 이전 버전에서는 결과에 백슬래시나 따옴표가 남을 수 있어요.

변수에서 온 `&`에도 똑같이 적용돼요.
변수의 값을 그대로 쓰려면 그 변수를 따옴표로 감싸요.

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### 따옴표와 패턴

일반 변수에 하듯 확장 전체를 큰따옴표로 감싸요.
안에 있는 패턴은 여전히 패턴으로 동작해요.

패턴이 변수에서 온다면 변수 값 안의 `*`, `?`, `[...]`가 와일드카드로 동작해요.
변수의 값을 문자 그대로 일치시키려면 그 변수를 따옴표로 감싸요.
이 예제에서 따옴표로 감싸지 않은 `***`는 어떤 텍스트와도 일치하므로 줄 전체가 제거돼요.

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### 기본값

이 확장들은 값이 없을 수도 있는 변수를 다뤄요.
변수에 값을 한 번도 준 적이 없으면 _설정되지 않음_ 상태이고, `name=""`처럼 값이 빈 문자열이면 _비어 있음_ 상태예요.

| 확장               | `name`이 설정되지 않았거나 비어 있을 때              |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | `word`로 확장돼요                                 |
| `${name:=word}`    | `word`를 `name`에 할당한 뒤 그 값으로 확장돼요      |
| `${name:?message}` | `message`를 오류로 출력하고 스크립트를 멈춰요 |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=`는 위치 매개변수에 할당할 수 없으니, 위치 매개변수에는 `:-`를 쓰면 돼요.

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

`:?`를 쓰면 값이 빠진 스크립트가 오류와 함께 멈춰요.

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

메시지 바로 앞의 `1`은 매개변수의 이름이에요.
스크립트 이름과 줄 번호는 스크립트에 따라 달라요.

반대로 동작하는 `${name:+word}`도 있어요. 이는 `name`에 값이 있을 때만 `word`로 확장돼요.

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

이 각각은 콜론 없이도 쓸 수 있어요. `${name-word}`, `${name=word}`, `${name?message}`, `${name+word}`처럼요.
이 경우 빈 값도 값으로 취급하고, 설정되지 않은 변수만 값이 없는 것으로 봐요.

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### 대소문자 바꾸기

`^^`는 값을 대문자로 바꾸고, `,,`는 소문자로 바꿔요.
`^`나 `,`를 하나만 쓰면 첫 문자만 바뀌어요.

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

대소문자를 바꾸려면 bash 4.0 이상이 필요해요.
macOS에 기본으로 들어 있는 bash는 더 오래된 버전이에요.

### 확장은 한 번에 하나씩

이런 형식 중 하나를 다른 형식의 결과에 적용할 수는 없어요. `${${path##*/}%.*}` 같은 것은 오류예요.
값에 두 가지 일을 하려면 두 단계를 거쳐요.

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

bash 매뉴얼에서는 [셸 매개변수 확장][param-exp]에서 이런 것들과 더 많은 내용을 설명해요.

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
