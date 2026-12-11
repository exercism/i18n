# 提示

## 通用

- 所有任务都使用`string match ?-nocase? pattern string`。
- 一定要用花括号`{...}`把字面通配符模式括起来，这样 Tcl 就不会在运行`string match`之前解释`[...]`或`\`。
- 查看 [Tcl `string` 手册页][tcl-string]，了解`string match`和通配符语法的完整细节。

## 1. 用通配符模式匹配路径

- 把`$pattern`和`$path`直接传给`string match`。

## 2. 不区分大小写地匹配路径

- 在`string match`中，把`-nocase`选项放在`$pattern`和`$path`之前。

## 3. 检查带版本的 API 路径

- 组合字面前缀`/api/v`、单个数字的字符类`[0-9]`、字面斜杠`/`，以及表示任意后续路径的`*`。

## 4. 检测通配符路由

- 用`\*`转义字面星号，并在它两侧各放一个`*`通配符，以便匹配`$route`中的任意位置。

## 5. 验证带方括号的标签

- 分别用`\[`和`\]`转义左方括号和右方括号。
- 在方括号之间组合`?`（一个字符）和`*`（零个或多个字符），要求里面至少有一个字符。

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
