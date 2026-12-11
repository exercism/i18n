# 소개

## 오류 처리

Tcl에서 오류는 특별한 예외 객체가 아니라, 오류 메시지와 메타데이터를 함께 담은 **반환 코드**예요.
모든 명령은 정상적인 결과(`return`이나 마지막 명령이 만들어 내는 값)와 함께 내부 정수 상태 코드도 만들어요. 정상적으로 끝나면 `0`(`ok`), 오류가 발생하면 `1`(`error`)이에요.
평소에는 결과 값만 보여요. Tcl이 `0`(`ok`)은 조용히 처리하기 때문이에요.
그런데 명령이 오류 코드(`1`)를 내놓으면, Tcl은 정상 실행을 멈추고 `try`나 `catch` 핸들러가 이를 잡아내거나 스크립트가 끝날 때까지 호출 스택을 거슬러 올라가요.

### 오류 발생시키기 (`error`, `throw`, `return -code error`)

Tcl에서 오류를 알리는 방법은 크게 세 가지예요.

- `error message`는 주어진 메시지로 일반적인 오류를 발생시켜요.
- `throw typeWords message`는 구조화된 오류 코드(중괄호 안에 공백으로 구분한 단어들, 예를 들어 `{INPUT INVALID_PORT}`)와 사람이 읽을 수 있는 `message`를 담아 오류를 발생시켜요.
- `return -code error -errorcode typeWords message`는 프로시저에서 선택적인 메타데이터와 함께 오류를 직접 반환해요.

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

호출하는 쪽에서 특정 오류 범주를 코드로 구분해야 한다면 `throw`(또는 `return -code error -errorcode ...`)를 사용해요.

### `try`로 구조화해서 처리하기

`try` 명령은 본문을 실행하고, 그 결과에 따라 `trap`, `on`, `finally` 절로 분기해요.

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}`는 `-errorcode`가 `pattern`으로 시작하는 오류를 잡아내요. 예를 들어 `trap {INPUT}`은 `{INPUT INVALID_PORT}`를 잡아내요.
  절은 순서대로 확인하므로, 더 구체적인 패턴을 일반적인 패턴보다 먼저 둬요.
- `on code {msgVar}`는 반환 코드로 일치 여부를 판단해요(`ok`, `error`, `return`, `break`, `continue` 또는 정수). `on error`는 `-errorcode`와 상관없이 모든 오류를 잡아요.
- `finally body`는 `try`(와 거기에 맞는 핸들러)가 끝난 뒤에 항상 실행돼요. 성공했든 오류가 발생했든 마찬가지예요.

메시지가 필요 없다면 변수 목록을 `{}`로 써도 되고, 옵션 딕셔너리까지 함께 받고 싶다면 `{msgVar optsVar}`로 써요. 딕셔너리는 학습 경로의 다른 곳에서 다뤄요.

### `catch`로 간단히 억제하기

간단한 확인에는 `catch`를 써요. `catch`는 스크립트를 실행하고 숫자 반환 코드를 반환해요(`ok`면 `0`, `error`면 `1`). 선택적인 변수에 스크립트의 결과(또는 오류 메시지)를 저장하기도 해요.

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

여러 갈래로 나뉘는 오류 처리나 확실한 정리가 필요하다면 `{msgVar}`보다 `try`를 선호해요.
