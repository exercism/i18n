# 说明

在这个练习中，你将使用正则表达式解析并清理有些凌乱的日志文件。

共有五个任务，每个任务都用一个过程来实现。

## 1. 检查日志行是否有效

实现 `isValidLine` 过程，检查某行日志是否以以下前缀之一开头：

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

它接收一个字符串`line`，如果该行有效则返回`1`，否则返回`0`。

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. 按自定义分隔符拆分日志行

实现 `splitLogLine` 过程，把一行日志拆分成数组。
分隔符以 `<` 开头，以 `>` 结尾，中间可以有零个或多个来自 `*`、`=`、`-` 和 `~` 的字符。

它接收一个字符串`line`，返回一个由子字符串组成的数组。

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. 统计包含带引号密码的行数

实现 `countQuotedPasswords` 过程，统计有多少行日志在双引号内包含单词`password`（不区分大小写）。
引号内的 `password` 前后可能还有其他文本。

它接收一个字符串数组`lines`，返回匹配行数的整数。

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. 移除行尾标记

实现 `removeEndOfLineText` 过程，移除每一处紧跟一个或多个数字的`end-of-line`。

它接收一个字符串`line`，返回清理后的字符串。

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. 用用户名给日志行打标签

实现 `tagWithUserName` 过程，找出提到用户的行，并在它们前面加上 `[USR] <username> `。
用户提及由单词`User`、一个或多个空白字符和一个用户名（一个或多个非空白字符）组成。

如果`line`不包含用户提及，则原样返回`line`。

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
