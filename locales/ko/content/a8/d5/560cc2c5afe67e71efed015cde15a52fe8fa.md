# 힌트

## 일반

- `for`와 `while`의 조건식은 항상 중괄호로 감싸고(`for {set i 0} {$i < $len} {incr i}`, `while {$days < $len}`), 조건 안의 부분식은 `[expr {...}]`로 감싸지 않아요.
- 배열의 모든 원소를 순서대로 방문할 때는 `foreach`를, 특정 인덱스 범위나 직접 정한 증가량을 다룰 때는 `for`를 사용해요.
- Tcl의 루프 명령은 `""`를 반환하므로, 루프 전에 누적 변수를 초기화하고 루프가 끝난 뒤에 반환해요.
- [루프 개념][loops], [배열 개념][lists], 그리고 [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break], [`continue`][tcl-continue]의 공식 Tcl 9.0 매뉴얼 페이지를 참고해요.

## 1. 찾아온 새의 총 개수 계산하기

- `foreach`를 사용해 `$birdsPerDay`의 일별 개수를 하나씩 순회해요(첫 번째 인자로는 `$` 없이 변수 이름을 넘겨요).
- `incr`로 각 날의 개수를 누적 합계에 더해요.

## 2. 특정 주에 찾아온 새의 개수 계산하기

- `expr {($week - 1) * 7}`로 `$week`의 시작 인덱스를 계산하고, 끝 인덱스는 그로부터 `7`일 뒤로 잡아요(끝 인덱스는 포함하지 않아요).
- 시작 인덱스부터 끝 인덱스까지 `for` 루프를 돌면서 `lindex`로 각 원소를 가져와요.

## 3. 집계 실수 고치기

- `incr`은 증가량 인자를 받을 수 있고(`incr i 2`), 이 인자는 `for` 루프의 `next` 스크립트에 바로 넣을 수 있다는 점을 기억해요.
- `lindex`로 현재 원소를 읽고 `1`을 더한 뒤, `lset`으로 `$i` 인덱스의 지역 변수 `birdsPerDay`를 갱신해요.

## 4. 목표 새 개수에 도달하는 데 걸린 날수 구하기

- `$target <= 0`인 경우는 먼저 `0`을 반환해 처리해요.
- `$birdsPerDay`에 아직 남은 날이 있고 누적 합계가 아직 `$target`보다 작은 동안 계속되는 `while` 루프를 사용해요(`$total >= $target`이 되면 `break`로 일찍 빠져나와도 돼요).
- 루프가 끝난 뒤에는 `$total`이 `$target`에 도달했는지 확인해서 날수를 반환할지 `-1`을 반환할지 정해요.

## 5. 카메라 고장 전 바쁜 날의 새 개수 합산하기

- `foreach`로 `$birdsPerDay`를 순회하며 각 날의 개수를 확인해요.
- 개수가 `-1`이면 `break`로 즉시 루프를 빠져나가요.
- 개수가 `5`보다 작으면 합계에 더하기 전에 `continue`로 이번 반복의 나머지를 건너뛰어요.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
