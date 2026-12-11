# 힌트

## 일반

- `oo::class create RemoteControlCar { ... }`로 클래스를 정의해요.
- 모든 객체는 자신만의 네임스페이스를 가지므로, `constructor`와 `method` 본문 안에서 `variable`을 사용하면 각 자동차의 상태를 따로 유지할 수 있어요.
- 자세한 내용은 [Tcl oo::class 매뉴얼][class-man], [Tcl my 매뉴얼][my-man], [Tcl self 매뉴얼][self-man]을 참고해요.

## 1. 새 원격 조종 자동차 만들기

- `RemoteControlCar` 클래스 본문 안에 `constructor {} { ... }`를 선언해요. 이 생성자는 `new`나 `create`로 자동차를 만들 때 자동으로 실행돼요.
- `variable`은 초깃값을 선택적으로 받을 수 있어요(`variable name value`). 그래서 생성자 안에서 명령 하나로 각 인스턴스 변수를 선언하고 초기화할 수 있어요.

## 2. 주행 거리 표시하기

- 메서드는 생성자에서 선언한 인스턴스 변수를 자동으로 볼 수 없어요. `distanceDisplay` 안에서 `variable`을 사용해 `distance`를 메서드의 스코프에 연결해요.
- 연결하고 나면, 안내문에서 설명한 표시 문자열 안에 이 값을 끼워 넣어요.

## 3. 배터리 잔량 표시하기

- `distance`에서 했던 것처럼 `variable`로 `battery`를 `batteryDisplay`에 연결해요.
- 먼저 조건문으로 배터리가 빈 경우를 처리하고, 그 밖의 경우에는 남은 백분율을 형식에 맞게 만들어요. `${battery}`처럼 중괄호를 쓰면 변수 이름이 뒤따르는 `%`와 확실히 구분돼요.

## 4. 자동차 주행시키기

- `method drive {}` 안에서 `variable`로 `battery`와 `distance`를 모두 연결해요.
- `if {$battery > 0}`로 갱신을 감싸고, `incr`로 `distance`와 `battery`를 갱신해요.

## 5. 상태와 객체 정체성 보고하기

- 메서드 안에서 `my`는 현재 객체의 다른 메서드를 호출해요. 그래서 `status`는 `distanceDisplay`와 `batteryDisplay`를 재사용해 두 결과를 합칠 수 있어요.
- 인자 없이 호출하면 `self`는 현재 객체의 명령 이름을 반환하므로, `carName`은 이 값을 그대로 반환할 수 있어요.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
