# Instructions

이 연습 문제에서는 정규 표현식을 사용해 다소 지저분한 로그 파일을 파싱하고 정리해요.

과제는 다섯 개이고, 각 과제는 프로시저 하나로 구현해요.

## 1. 로그 줄이 유효한지 확인하기

`isValidLine` 프로시저를 구현해 로그 줄이 다음 접두사 중 하나로 시작하는지 확인해요.

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

문자열 `line`을 인자로 받아, 줄이 유효하면 `1`을, 그렇지 않으면 `0`을 반환해요.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. 로그 줄을 사용자 정의 구분자로 나누기

`splitLogLine` 프로시저를 구현해 로그 줄을 여러 부분으로 이루어진 배열로 나눠요.
구분자는 `<`로 시작해서 `>`로 끝나고, 그 사이에 `*`, `=`, `-`, `~` 가운데 하나에 해당하는 문자가 0개 이상 들어 있어요.

문자열 `line`을 인자로 받아 부분 문자열의 배열을 반환해요.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. 따옴표로 묶인 비밀번호가 있는 줄 세기

`countQuotedPasswords` 프로시저를 구현해, 큰따옴표 안에 `password`라는 단어(대소문자 구분 없음)가 들어 있는 로그 줄이 몇 개인지 세요.
따옴표 안에서 `password` 앞이나 뒤에 다른 텍스트가 있어도 돼요.

문자열 배열 `lines`를 인자로 받아, 해당하는 줄의 개수를 정수로 반환해요.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. 줄 끝 표시 제거하기

`removeEndOfLineText` 프로시저를 구현해, `end-of-line` 바로 뒤에 숫자가 한 개 이상 이어지는 부분을 모두 제거해요.

문자열 `line`을 인자로 받아 정리된 문자열을 반환해요.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. 사용자 이름으로 줄에 태그 붙이기

`tagWithUserName` 프로시저를 구현해, 사용자를 언급한 줄을 찾아 그 앞에 `[USR] <username> `를 붙여요.
사용자 언급은 `User`라는 단어 뒤에 공백 문자 한 개 이상과 사용자 이름(공백이 아닌 문자 한 개 이상)이 이어지는 형태예요.

`line`에 사용자 언급이 없으면 `line`을 그대로 반환해요.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
