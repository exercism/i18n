# 提示

## 一般

- 所有任務都使用`string match ?-nocase? pattern string`。
- 一律用大括號`{...}`把字面上的 glob 模式包起來，這樣 Tcl 才不會在`string match`執行之前就先解讀`[...]`或`\`。
- `string match`與 glob 語法的完整說明，請參考 [Tcl `string` 手冊頁][tcl-string]。

## 1. 用 glob 模式比對路徑

- 直接把`$pattern`和`$path`傳給`string match`。

## 2. 以不分大小寫的方式比對路徑

- 在`string match`裡把`-nocase`選項放在`$pattern`和`$path`前面。

## 3. 檢查帶版本的 API 路徑

- 把字面前綴`/api/v`、單一數字的字元類別`[0-9]`、字面的`/`，以及代表任意後續路徑的`*`組合起來。

## 4. 偵測萬用字元路由

- 用`\*`跳脫字面上的星號，並在兩側各加上`*`萬用字元，讓它能在`$route`中的任何位置比對。

## 5. 驗證以方括號包住的標籤

- 把開頭和結尾的方括號分別跳脫成`\[`和`\]`。
- 在方括號之間組合`?`（一個字元）和`*`（零或多個字元），要求括號內至少要有一個字元。

[tcl-string]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/string.html
