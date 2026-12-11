# 提示

## 一般

- 用`oo::class create RemoteControlCar { ... }`定義類別。
- 每個物件都有自己的命名空間，所以在`constructor`和`method`本體裡使用`variable`，就能讓每台車的狀態彼此獨立。
- 完整細節請參考 [Tcl oo::class 手冊][class-man]、[Tcl my 手冊][my-man]與 [Tcl self 手冊][self-man]。

## 1. 建立一台全新的遙控車

- 在`RemoteControlCar`類別本體裡宣告`constructor {} { ... }`，當車子用`new`或`create`建立時，它會自動執行。
- `variable`可以接受選用的初始值（`variable name value`），所以你可以在建構子裡用一個指令就宣告並初始化每個實例變數。

## 2. 顯示行駛的距離

- 方法不會自動看到在建構子裡宣告的實例變數；請在`distanceDisplay`裡使用`variable`，把`distance`連結到這個方法的作用域。
- 連結之後，把它內插到題目說明裡所述的顯示字串中。

## 3. 顯示電池電量百分比

- 用`variable`把`battery`連結到`batteryDisplay`，就像你對`distance`做的那樣。
- 先用條件判斷處理電池沒電的情況，其餘情況則格式化剩下的百分比（像`${battery}`這樣的大括號能讓變數名稱和後面的`%`清楚分開）。

## 4. 駕駛這台車

- 在`method drive {}`裡用`variable`同時連結`battery`和`distance`。
- 用`if {$battery > 0}`包住更新的動作，並用`incr`更新`distance`和`battery`。

## 5. 回報狀態與物件身分

- 在方法裡，`my`會呼叫目前物件上的另一個方法，所以`status`可以重複使用`distanceDisplay`和`batteryDisplay`，並結合它們的結果。
- `self`在沒有引數的情況下呼叫時，會回傳目前物件的指令名稱，`carName`可以直接回傳它。

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
