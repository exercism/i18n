# 소개

문자열은 **바이트**의 나열이에요.
일반적인 영어 알파벳 글자는 한 바이트가 한 글자예요.
`é`, `世`, `🌙`처럼 대부분의 다른 문자는 두 바이트 이상을 차지해요.

## 바이트와 코드 포인트

유니코드는 모든 문자에 숫자를 부여하는데, 이 숫자를 **코드 포인트**라고 해요.
`A`는 65, `é`는 233, `世`는 19990이에요.

**UTF-8**은 이런 숫자를 바이트로 저장하는 일반적인 방법이에요.
코드 포인트 하나는 1바이트에서 4바이트까지 차지해요.

`#` 연산자와 이미 알고 있는 문자열 메서드는 문자 단위가 아니라 바이트 단위로 동작해요.

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse`도 같은 문제가 있어요. 바이트를 뒤집기 때문에 여러 바이트로 이루어진 문자는 전부 엉망이 돼요.

## `utf8` 라이브러리

Lua에 내장된 `utf8` 라이브러리는 코드 포인트 단위로 동작해요.

`utf8.len`은 코드 포인트의 개수를 세요.

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

문자열이 올바른 UTF-8이 아니면(예를 들어 문자가 반토막 난 경우), `utf8.len`은 `nil`을 반환해요.

## 문자와 숫자 사이의 변환

`utf8.codepoint text`는 첫 번째 문자의 코드 포인트를 알려줘요.
다른 문자를 읽고 싶다면 그 문자가 시작하는 바이트 위치를 두 번째 인자로 넘겨요.
`utf8.char`는 반대로 하나 이상의 숫자를 문자열로 바꿔줘요.

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## 모든 문자 방문하기

`utf8.codes`는 `for`문과 함께 사용해요.
반복할 때마다 두 개의 값을 주는데, 문자가 시작하는 바이트 위치와 그 문자의 코드 포인트예요.

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

`utf8.char code`를 사용하면 각 숫자를 다시 문자로 바꿀 수 있어요.
위치가 필요 없다면 `_`라는 이름을 붙여요.

## 문자가 차지하는 바이트 찾기

문자열을 문자 단위로 잘라 내려면 각 문자가 어떤 바이트를 차지하는지 알아야 해요.
`utf8.offset text, n`은 두 개의 숫자를 반환하는데, `n`번째 문자의 첫 번째 바이트 위치와 마지막 바이트 위치예요.
MoonScript 함수는 값을 두 개 이상 반환할 수 있어요.
두 값을 모두 받으려면 `=` 왼쪽에 쉼표로 구분한 변수 이름 두 개를 적어요.

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

`n`이 음수이면 끝에서부터 세기 때문에 `-1`은 마지막 문자가 돼요.

여러 문자를 가져오려면 첫 번째 문자의 시작 위치와 마지막 문자의 끝 위치를 사용해요.

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

`start`처럼 변수를 하나만 적으면 첫 번째 숫자만 얻어요.

`n`이 문자 개수보다 하나 더 크면 `utf8.offset`은 여전히 숫자를 반환하는데, 문자열 끝 바로 다음 위치예요.
그보다 더 크면 `nil`을 반환해요.
`n`번째 문자가 실제로 존재하는지 확인하려면 `n`을 `utf8.len text`와 비교해요.
