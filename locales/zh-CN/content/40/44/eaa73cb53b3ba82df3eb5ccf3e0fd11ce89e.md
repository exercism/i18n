# 数组

Tcl 数组是关联哈希表（字符串键到值），在变量层面实现。每个元素`arr(key)`的行为都像一个独立的变量：你可以直接对它`set`、`append`、`lappend`、`incr`和`unset`。

## 数组语法与键的替换

在`$arr(key)`或`set arr(key) value`中，Tcl 会对`key`进行变量替换和命令替换，但不会做分词：

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

避免在括号内给键加引号（`$qty("red apple")`查找的键名里真的包含双引号字符！）。
如果你想在一个数组元素紧跟着字母或数字的地方做插值，就把整个引用用大括号包起来：`${qty(red apple)}kg`。

## 核心`array`子命令

- `array set arrName list`：从偶数长度的键值列表填充`arrName`。如果`arrName`还不存在，调用`array set arrName {}`会创建一个空数组。
- `array get arrName ?pattern?`：把匹配的条目导出为扁平的键值列表（顺序未定义）。
- `array names arrName ?mode? ?pattern?`：返回匹配的键（`-exact`、`-glob`或`-regexp`；默认为`-glob`）。
- `array size arrName`：返回元素个数（如果`arrName`不存在则为`0`）。
- `array exists arrName`：如果`arrName`是数组则返回`1`，如果它是标量或不存在则返回`0`。
- `array unset arrName ?pattern?`：删除匹配的元素；省略`pattern`时删除整个数组变量。
- `array default set arrName value`（Tcl 9 / 8.7）：设置一个默认值，在通过`$arrName(missing)`读取缺失的键时返回。

## 用`parray`和全局`env`数组调试

`parray arrName ?pattern?`会把`arrName`中每个匹配的元素按键排序打印到标准输出，在`tclsh`里做交互式调试时很方便。

Tcl 通过内置的全局数组`env`暴露进程的环境变量：

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

修改`env(VAR)`会更新从 Tcl 启动的子进程所继承的环境。

## 传递数组，以及在`array`和`dict`之间做选择

因为数组不是值，你不能写`return $myArray`，也不能把`$myArray`作为过程参数传进去。相反，你可以：

1. 用`array get`和`array set`在数组与列表/字典之间转换，或者
2. 传递数组的**名字**，并在被调用方用`upvar`把它链接过去。

在现代 Tcl（8.5+ 和 9.x）中，对于按值在过程之间传递或需要嵌套的结构化数据，优先使用`dict`；对于局部的可变表、`env`或基于变量的绑定（例如`-textvariable`或`vwait`），则使用`array`。
