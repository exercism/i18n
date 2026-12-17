# 지시사항

이 연습 문제에서는 로그 파일의 줄들을 처리해요.

각 로그 줄은 다음과 같은 형태의 문자열이에요:

```text
[<LEVEL>]: <MESSAGE>
```

로그 레벨은 세 가지예요:

- `INFO`
- `WARNING`
- `ERROR`

이 연습 문제의 모든 문자열은 ASCII 문자로만 이루어져 있고, 문자열 안의 공백은 빈칸(스페이스)뿐이에요.

`log_levels.f90` 파일에는 세 함수가 이미 선언되어 있지만, 각 함수는 빈 문자열을 반환해요.
각 자리 표시자를 직접 작성한 코드로 바꿔요.
각 함수는 로그 줄을 담은 인자 `line` 하나를 `character(len=*)`로 받고, 필요한 길이에 딱 맞는 문자열을 반환해요.

## 1. 로그 줄에서 메시지 가져오기

로그 줄에서 메시지를 반환하는 `message` 함수를 완성해요:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

메시지의 앞과 뒤에 있는 빈칸은 모두 제거해요:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

메시지 자체에 콜론(:)이 들어 있을 수도 있어요.

## 2. 로그 줄에서 로그 레벨 가져오기

로그 줄에서 대괄호를 뺀 로그 레벨을 반환하는 `log_level` 함수를 완성해요:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. 로그 줄 형식 바꾸기

메시지 뒤에 빈칸과 괄호로 감싼 로그 레벨을 이어 붙여 반환하는 `reformat` 함수를 완성해요:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
