# 배열

Tcl의 배열은 변수 수준에서 구현된 연관 해시 테이블(문자열 키에서 값으로)이에요. 각 원소 `arr(key)`는 개별 변수처럼 동작해요. `set`, `append`, `lappend`, `incr`, `unset`을 직접 적용할 수 있어요.

## 배열 문법과 키 치환

`$arr(key)`나 `set arr(key) value` 안에서 Tcl은 `key`에 대해 변수 치환과 명령 치환을 수행하지만, 단어 분리는 하지 않아요.

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

괄호 안의 키에는 따옴표를 붙이지 마세요(`$qty("red apple")`은 이름에 큰따옴표 문자가 그대로 들어간 키를 찾아요!). 배열 원소를 바로 뒤따르는 문자나 숫자와 이어서 쓰고 싶다면, 참조 전체를 중괄호로 감싸요: `${qty(red apple)}kg`.

## 핵심 `array` 하위 명령

- `array set arrName list`: 짝수 길이의 키-값 리스트로 `arrName`을 채워요. `arrName`이 아직 없을 때 `array set arrName {}`을 호출하면 빈 배열을 만들어요.
- `array get arrName ?pattern?`: 일치하는 항목을 평평한 키-값 리스트로 내보내요(순서는 정해져 있지 않아요).
- `array names arrName ?mode? ?pattern?`: 일치하는 키를 반환해요(`-exact`, `-glob`, `-regexp`; 기본값은 `-glob`).
- `array size arrName`: 원소 개수를 반환해요(`arrName`이 없으면 `0`).
- `array exists arrName`: `arrName`이 배열이면 `1`, 스칼라거나 존재하지 않으면 `0`을 반환해요.
- `array unset arrName ?pattern?`: 일치하는 원소를 삭제하고, `pattern`을 생략하면 배열 변수 전체를 삭제해요.
- `array default set arrName value` (Tcl 9 / 8.7): `$arrName(missing)`으로 없는 키를 읽을 때 반환할 기본값을 설정해요.

## `parray`와 전역 `env` 배열로 디버깅하기

`parray arrName ?pattern?`은 `arrName`에서 일치하는 각 원소를 키 순서로 정렬해 표준 출력에 보여줘요. `tclsh`에서 대화형으로 디버깅할 때 편리해요.

Tcl은 내장 전역 배열 `env`를 통해 프로세스 환경 변수를 다룰 수 있게 해줘요:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

`env(VAR)`을 수정하면 Tcl에서 실행한 자식 프로세스가 물려받는 환경도 함께 바뀌어요.

## 배열 전달하기, 그리고 `array`와 `dict` 중에서 고르기

배열은 값이 아니기 때문에 `return $myArray`라고 쓰거나 `$myArray`를 프로시저 인자로 넘길 수 없어요. 대신 다음 중 하나를 해요:

1. `array get`과 `array set`으로 배열과 리스트/딕셔너리를 서로 변환하거나,
2. 배열의 **이름**을 넘기고, 호출받는 쪽에서 `upvar`로 연결하거나.

최신 Tcl(8.5 이상, 9.x)에서는 값으로 프로시저 사이를 오가거나 중첩이 필요한 구조적 데이터에는 `dict`를 쓰고, 지역에서 변경하는 테이블이나 `env`, 변수에 연결된 바인딩(`-textvariable`이나 `vwait` 같은)에는 `array`를 사용해요.
