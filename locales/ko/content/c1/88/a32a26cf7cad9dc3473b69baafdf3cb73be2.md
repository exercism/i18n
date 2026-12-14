# 지침

Elon은 무선 조종 자동차를 여러 대 가지고 있어요. 이 자동차들을 코드로 모델링해 볼 거예요.
모든 자동차는 배터리가 가득 찬 상태로 시작하고, 버튼을 누를 때마다 정해진 거리만큼 이동하며, 그 과정에서 전력을 조금씩 소모해요.

모듈은 클래스 하나, `RemoteControlCar`를 반환해요.

## 1. 자동차 만들기

클래스 `RemoteControlCar`를 정의해요.
생성자는 자동차의 이름을 받아요.
새 자동차는 다음 속성을 가져요:

- `name`: 생성자에 전달한 이름.
- `battery`: `100`, 남은 전력의 백분율.
- `distance`: `0`, 주행한 미터 수.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. 자동차 운전하기

`drive` 메서드를 추가해요.
호출할 때마다 자동차를 `20`미터 이동시키고 배터리의 `1`퍼센트를 사용해요.

남은 배터리 전력이 한 번 주행에 필요한 양보다 적으면 자동차는 움직이지 않고 배터리도 변하지 않아요.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. 디스플레이 읽기

반환값이 `Driven <distance> metres`인 `display_distance` 메서드를 추가해요.

`display_battery` 메서드는 `Battery at <battery>%`를 반환하고, 배터리가 `0`이면 `Battery empty`를 반환해요.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. 자동차 맞춤 설정하기

생성자가 선택적 두 번째 인자로 `speed`와 `drain` 키를 가진 테이블을 받을 수 있게 해요.

- `speed`는 자동차가 주행할 때마다 이동하는 미터 수예요.
  `speed` 필드에 저장해요.
  기본값은 `20`이에요.
- `drain`은 주행할 때마다 사용하는 배터리의 백분율이에요.
  `drain` 필드에 저장해요.
  기본값은 `1`이에요.

각 키는 물론 테이블 전체도 생략할 수 있어요.
`drive`가 이 필드들을 사용하도록 수정해요.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. 자동차 수 세기

지금까지 만들어진 자동차 수를 `0`에서 시작하는 클래스 속성 `cars_built`에 기록해요.

각 자동차에 `serial` 필드를 부여해요. 처음 만들어진 자동차는 `1`, 두 번째 자동차는 `2`, 그다음은 계속 이어져요.

이 자동차 이후에 만들어진 자동차가 없으면 `true`를, 그렇지 않으면 `false`를 반환하는 `is_newest` 메서드를 추가해요.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. PIN으로 자동차 보호하기

자동차의 PIN을 저장하는 `set_pin` 메서드와, 추측값을 받아 자동차의 PIN과 일치하면 `true`를 반환하는 `unlock` 메서드를 추가해요.
추측값이 틀리거나 PIN이 설정되지 않았다면 `unlock`은 `false`를 반환해요.

PIN은 비공개여야 해요. 자동차나 클래스의 어떤 필드에도 저장하면 안 돼요.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. 리모컨 버튼 나눠주기

함수를 반환하는 `button` 메서드를 추가해요.
그 함수를 인자 없이 호출하면, 메서드가 호출된 자동차를 주행시켜요.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
