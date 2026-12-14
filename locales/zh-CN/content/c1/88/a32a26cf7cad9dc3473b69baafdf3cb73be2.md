# 说明

Elon 有一批遥控汽车，你要用代码把它们建模出来。每辆车一开始都是满电，每次按下按钮都会前进固定的距离，同时消耗一点电量。

你的模块返回一个类：`RemoteControlCar`。

## 1. 造一辆车

定义 `RemoteControlCar` 类。
它的构造函数接收汽车的名字。
一辆新车有：

- `name`：传给构造函数的名字。
- `battery`：`100`，剩余电量的百分比。
- `distance`：`0`，已行驶的米数。

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. 让汽车行驶

添加一个 `drive` 方法。
每次调用让汽车前进 `20` 米，并消耗 `1`% 的电量。

如果剩余电量少于一次行驶所需，汽车就不动，电量也不变。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. 读取显示信息

添加 `display_distance` 方法，返回 `Driven <distance> metres`。

添加 `display_battery` 方法，返回 `Battery at <battery>%`；当电量为 `0` 时返回 `Battery empty`。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. 定制一辆车

让构造函数接收一个可选的第二个参数：一个带有 `speed` 和 `drain` 两个键的表。

- `speed` 是汽车每次行驶的米数。
  把它存到 `speed` 字段里。
  默认值是 `20`。
- `drain` 是每次行驶消耗的电量百分比。
  把它存到 `drain` 字段里。
  默认值是 `1`。

两个键可以省略其中一个，整个表也可以省略。
修改 `drive`，让它使用这两个字段。

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. 统计汽车数量

用一个名为 `cars_built` 的类属性记录一共造了多少辆车，它的初始值为 `0`。

给每辆车一个 `serial` 字段：第一辆造出来的车序号是 `1`，第二辆是 `2`，依此类推。

添加 `is_newest` 方法：如果这辆车之后没有再造成别的车，就返回 `true`，否则返回 `false`。

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. 用 PIN 保护汽车

添加 `set_pin` 方法，为汽车保存一个 PIN；再添加 `unlock` 方法，它接收一个猜测值，如果与汽车的 PIN 一致就返回 `true`。
如果猜错了，或者还没有设置 PIN，`unlock` 就返回 `false`。

PIN 必须是私有的：不能存放在汽车或类的任何字段里。

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. 发放一个遥控按钮

添加 `button` 方法，它返回一个函数。
不带参数调用这个函数，就会驱动当初调用该方法的这辆车。

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
