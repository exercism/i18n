# 지시 사항

이 연습 문제에서는 서비스의 로깅 파이프라인에서 사용할 진단 로그 서식 지정 도우미와 심각도 코드 파싱 도우미를 구현해요.

## 1. 정렬된 로그 항목 서식 지정하기

`format_entry(code, level, message)`를 구현해요. 이 함수는 로그 한 줄을 `[<code>] <LEVEL> <message>` 형식으로 만들어요:

- `code`는 정수이며, 앞에 0을 채워 최소 세 자리로 맞춰요(`%03d`).
- `level`은 문자열이며, 대문자로 바꾼 뒤 8자 폭의 필드에 왼쪽으로 정렬해요.
- `message`는 공백 한 칸 뒤에 이어 붙여요.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. 16진수 상태 코드 서식 지정하기

`format_hex_code(code)`를 구현해요. 이 함수는 정수 `code`를 `"0x"`로 시작하는 대문자 16진수 문자열로 만들며, 최소 두 자리의 16진수를 사용해요:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. 지연 시간 측정값 서식 지정하기

`format_latency(seconds)`를 구현해요. 이 함수는 숫자 `seconds` 값을 소수점 이하 두 자리까지 표시하고 뒤에 `"s"`를 붙여요:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. 주어진 진법으로 심각도 코드 파싱하기

`parse_severity(text, base)`를 구현해요. 이 함수는 `base` 진법(`2`부터 `36`까지)의 정수 문자열 `text`를 파싱하고, 파싱한 숫자를 반환해요. 유효하지 않으면 `nil`을 반환해요:

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. 안전한 출력을 위해 로그 메시지를 따옴표로 감싸기

`quote_message(message)`를 구현해요. 이 함수는 `message`를 Lua 문자열 리터럴로 사용할 수 있도록 안전하게 따옴표로 감싸고 이스케이프한 값을 반환해요:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
