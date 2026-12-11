# 简介

## 错误处理

在 Tcl 中，错误并不是特殊的异常对象，而是**返回码**，并附带一条错误消息和元数据。
除了正常结果（由 `return` 或最后一条命令产生的值）之外，每条命令还会产生一个内部的整数状态码：正常完成时为 `0`（`ok`），发生错误时为 `1`（`error`）。
通常你只会看到结果值，因为 Tcl 会静默处理 `0`（`ok`）。
但当命令产生错误码（`1`）时，Tcl 会中止正常执行，并沿调用栈逐层退出，直到某个 `try` 或 `catch` 处理程序捕获它，或者脚本终止。

### 抛出错误（`error`、`throw` 和 `return -code error`）

Tcl 提供了三种主要的报错方式：

- `error message` 抛出一个通用错误，并带上给定的消息。
- `throw typeWords message` 抛出一个错误，它带有结构化的错误码（花括号中以空格分隔的单词，例如 `{INPUT INVALID_PORT}`）和一段人类可读的 `message`。
- `return -code error -errorcode typeWords message` 直接从过程中返回一个错误，并可附带可选的元数据。

```tcl
proc parse_port {value} {
    # `string is integer -strict` checks for a whole number (covered in more detail later)
    if {![string is integer -strict $value]} {
        throw {INPUT INVALID_PORT} "port must be an integer, got: $value"
    }
    if {$value < 1 || $value > 65535} {
        error "port out of range: $value"
    }
    return $value
}
```

如果调用方需要在程序中区分具体的错误类别，就用 `throw`（或 `return -code error -errorcode ...`）。

### 用 `try` 进行结构化处理

`try` 命令会求值一段主体代码，并分派到 `trap`、`on` 和 `finally` 子句：

```tcl
try {
    set port [parse_port "abc"]
} trap {INPUT INVALID_PORT} {msg} {
    puts "Bad input: $msg"
} on error {msg} {
    puts "Other error: $msg"
} finally {
    puts "Done checking port"
}
# => Bad input: port must be an integer, got: abc
# => Done checking port
```

- `trap pattern {msgVar}` 匹配 `-errorcode` 以 `pattern` 开头的错误（例如 `trap {INPUT}` 能匹配 `{INPUT INVALID_PORT}`）。
  各子句按顺序检查，所以要把更具体的模式放在更宽泛的模式前面。
- `on code {msgVar}` 按返回码匹配（`ok`、`error`、`return`、`break`、`continue` 或某个整数）。
  `on error` 会捕获任何错误，不管它的 `-errorcode` 是什么。
- `finally body` 总是在 `try`（以及任何匹配的处理程序）结束后运行，无论它是成功还是抛出了错误。

变量列表 `{msgVar}` 也可以写成 `{}`（如果你不需要这条消息），或者写成 `{msgVar optsVar}`，以便同时捕获一个选项字典（字典在学习路径的其他地方会讲到）。

### 用 `catch` 快速抑制错误

对于简单的检查，`catch` 会求值一段脚本，并返回它的数字返回码（`ok` 为 `0`，`error` 为 `1`）。
它还会把脚本的结果（或错误消息）存入一个可选的变量：

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

如果需要多分支的错误处理，或者要保证清理一定执行，优先使用 `try` 而不是 `catch`。
