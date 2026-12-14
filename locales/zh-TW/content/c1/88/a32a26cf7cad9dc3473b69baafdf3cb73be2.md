# 說明

Elon 有一批遙控車，你要用程式碼把它們模擬出來。
每輛車一開始都是滿電，每次按下按鈕就行駛固定距離，過程中會消耗一點電力。

你的模組會回傳一個類別`RemoteControlCar`。

## 1. 打造一輛車

定義類別`RemoteControlCar`。
它的建構子接收車子的名稱。
全新的車子會有：

- `name`：傳給建構子的名稱。
- `battery`：`100`，剩餘電力的百分比。
- `distance`：`0`，已行駛的公尺數。

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. 駕駛車子

新增一個`drive`方法。
每次呼叫會讓車子移動`20`公尺，並用掉`1`%的電力。

如果剩餘電力比一次駕駛所需還少，車子就不會移動，電力也不會改變。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. 讀取顯示器

新增一個`display_distance`方法，回傳`Driven <distance> metres`。

新增一個`display_battery`方法，回傳`Battery at <battery>%`；當電力為`0`時則回傳`Battery empty`。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. 自訂車子

讓建構子接受一個選用的第二引數：一個帶有`speed`和`drain`兩個鍵的表格。

- `speed`是每次駕駛時車子移動的公尺數。
  將它存到`speed`欄位。
  預設值是`20`。
- `drain`是每次駕駛消耗的電力百分比。
  將它存到`drain`欄位。
  預設值是`1`。

這兩個鍵可以只給其中一個，也可以整個表格都不給。
更新`drive`，讓它使用這些欄位。

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. 計算車輛數

用一個名為`cars_built`的類別屬性記錄總共打造了幾輛車，它一開始是`0`。

給每輛車一個`serial`欄位：第一輛打造的車序號是`1`，第二輛是`2`，依此類推。

新增一個`is_newest`方法，如果這輛車之後沒有再打造其他車，就回傳`true`，否則回傳`false`。

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. 用 PIN 保護車子

新增一個`set_pin`方法，為車子儲存一組 PIN；再新增一個`unlock`方法，它接收一個猜測值，如果和車子的 PIN 相符就回傳`true`。
如果猜錯，或還沒設定 PIN，`unlock`就回傳`false`。

PIN 必須是私密的：不能存在車子或類別的任何欄位裡。

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. 提供一個遙控按鈕

新增一個`button`方法，它會回傳一個函式。
不帶引數呼叫那個函式時，就會駕駛當初呼叫方法的車子。

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
