# 说明

在本练习中，你将为一个服务的日志流水线实现诊断日志格式化与严重级别代码解析的辅助函数。

## 1. 格式化对齐的日志条目

实现`format_entry(code, level, message)`，它把一行日志格式化为`[<code>] <LEVEL> <message>`：

- `code`是一个整数，格式化为至少 3 位数字，不足时在前面补零（`%03d`）。
- `level`是一个字符串，转换为大写，并在 8 个字符宽的字段中左对齐。
- `message`会在一个空格之后追加。

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. 格式化十六进制状态码

实现`format_hex_code(code)`，它把整数`code`格式化为带`"0x"`前缀、至少 2 位十六进制数字的大写十六进制字符串：

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. 格式化延迟测量值

实现`format_latency(seconds)`，它把数值`seconds`格式化为保留 2 位小数，并在后面加上`"s"`：

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. 按给定进制解析严重级别代码

实现`parse_severity(text, base)`，它按`base`（从`2`到`36`）解析整数字符串`text`，并返回解析出的数字（如果无效则返回`nil`）：

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. 为安全输出给日志消息加引号

实现`quote_message(message)`，它返回安全地加上引号并转义后的`message`，形式为 Lua 字符串字面量：

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
