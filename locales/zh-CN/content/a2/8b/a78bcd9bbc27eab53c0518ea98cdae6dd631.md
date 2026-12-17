# 说明

在本练习中，你将处理日志文件中的每一行。

每一行日志都是一个字符串，格式如下：

```text
[<LEVEL>]: <MESSAGE>
```

日志级别有三种：

- `INFO`
- `WARNING`
- `ERROR`

本练习中的所有字符串都只包含 ASCII 字符，其中的空白字符只有空格。

文件`log_levels.f90`中已经声明了这三个函数，但每个函数都返回空字符串。
用你自己的代码替换每一处占位符。
每个函数都接收一个实参`line`，也就是那行日志，类型为`character(len=*)`，并返回一个长度恰好合适的字符串。

## 1. 从日志行中获取消息

补全`message`函数，让它返回日志行中的消息：

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

删除消息开头和结尾的所有空格：

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

消息本身可能包含冒号。

## 2. 从日志行中获取日志级别

补全`log_level`函数，让它返回日志行中的日志级别，不含方括号：

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. 重新格式化日志行

补全`reformat`函数，让它返回消息，后面跟一个空格和括号中的日志级别：

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
