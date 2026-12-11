# 提示

## 通用

- 用 `oo::class create RemoteControlCar { ... }` 定义类。
- 每个对象都有自己的命名空间，所以在 `constructor` 和 `method` 的方法体里使用 `variable`，就能让每辆车的状态互相独立。
- 完整细节参见 [Tcl oo::class 手册][class-man]、[Tcl my 手册][my-man] 和 [Tcl self 手册][self-man]。

## 1. 创建一辆全新的遥控汽车

- 在 `RemoteControlCar` 类体里声明 `constructor {} { ... }`，用 `new` 或 `create` 创建汽车时它会自动运行。
- `variable` 可以接受一个可选的初始值（`variable name value`），所以可以在构造函数里用一条命令声明并初始化每个实例变量。

## 2. 显示行驶的距离

- 方法不会自动看到构造函数里声明的实例变量；在 `distanceDisplay` 里用 `variable` 把 `distance` 链接到方法的作用域中。
- 链接好之后，把它插值到说明中描述的那段显示字符串里。

## 3. 显示电量百分比

- 和 `distance` 一样，用 `variable` 把 `battery` 链接到 `batteryDisplay` 中。
- 先用条件判断处理电量耗尽的情况，否则就格式化剩余百分比（像 `${battery}` 这样的花括号能让变量名和后面的 `%` 清楚分开）。

## 4. 驾驶汽车

- 在 `method drive {}` 里用 `variable` 同时链接 `battery` 和 `distance`。
- 用 `if {$battery > 0}` 判断是否更新，再用 `incr` 更新 `distance` 和 `battery`。

## 5. 报告状态和对象身份

- 在方法内部，`my` 会调用当前对象上的另一个方法，所以 `status` 可以复用 `distanceDisplay` 和 `batteryDisplay`，并把它们的结果组合起来。
- 不带参数调用时，`self` 返回当前对象的命令名，`carName` 可以直接把它返回。

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
