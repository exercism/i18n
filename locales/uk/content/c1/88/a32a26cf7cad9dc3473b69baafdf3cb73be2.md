# Інструкції

В Елона є колекція радіокерованих машин, і ми збираємося змоделювати їх у коді.
Кожна машина починає з повним зарядом, проїжджає фіксовану відстань щоразу, коли ми натискаємо кнопку, і потроху витрачає енергію.

Наш модуль повертає один клас, `RemoteControlCar`.

## 1. Створімо машину

Визначмо клас `RemoteControlCar`.
Його конструктор приймає назву машини.
Нова машина має:

- `name`: назва, передана конструктору.
- `battery`: `100`, відсоток залишкового заряду.
- `distance`: `0`, кількість пройдених метрів.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Керуймо машиною

Додаймо метод `drive`.
Кожен виклик переміщує машину на `20` метрів і витрачає `1` відсоток заряду.

Якщо залишок заряду менший, ніж витрачає одна поїздка, машина не рухається і заряд не змінюється.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Читаймо дисплеї

Додаймо метод `display_distance`, який повертає `Driven <distance> metres`.

Додаймо метод `display_battery`, який повертає `Battery at <battery>%` або `Battery empty`, коли заряд дорівнює `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Налаштуймо машину

Нехай конструктор приймає необовʼязковий другий аргумент: таблицю з ключами `speed` і `drain`.

- `speed` задає кількість метрів, яку машина проїжджає за кожну поїздку.
  Зберігаємо це значення в полі `speed`.
  Типове значення: `20`.
- `drain` задає відсоток заряду, який витрачає кожна поїздка.
  Зберігаємо це значення в полі `drain`.
  Типове значення: `1`.

Можна пропустити будь-який із ключів або й усю таблицю.
Оновимо `drive`, щоб він використовував ці поля.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Рахуймо машини

Рахуймо, скільки машин побудовано, у властивості класу `cars_built`, яка починається з `0`.

Дамо кожній машині поле `serial`: перша побудована машина має серійний номер `1`, друга має `2`, і так далі.

Додаймо метод `is_newest`, який повертає `true`, якщо після цієї машини не побудовано жодної іншої, і `false` в іншому разі.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Захистімо машину PIN-кодом

Додаймо метод `set_pin`, який зберігає PIN-код машини, і метод `unlock`, який приймає спробу вгадати код і повертає `true`, якщо вона збігається з PIN-кодом машини.
`unlock` повертає `false`, якщо спроба неправильна або якщо PIN-код не встановлено.

PIN-код має бути приватним: його не можна зберігати в жодному полі машини чи класу.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Видаймо кнопку дистанційного керування

Додаймо метод `button`, який повертає функцію.
Виклик цієї функції без аргументів приводить у рух машину, для якої викликали метод.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
