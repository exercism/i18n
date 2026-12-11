# 簡介

## 錯誤處理

在 Tcl 裡，錯誤不是特殊的例外物件，而是**回傳碼**，並附帶一則錯誤訊息與中繼資料。
除了正常的結果（也就是 `return` 或最後一個指令所產生的值）之外，每個指令還會產生一個內部的整數狀態碼：正常完成時是 `0`（`ok`），發生錯誤時則是 `1`（`error`）。
一般情況下你只看得到結果值，因為 Tcl 會默默處理 `0`（`ok`）。
不過，當某個指令產生錯誤碼（`1`）時，Tcl 會停止正常執行，並沿著呼叫堆疊往上層回溯，直到某個 `try` 或 `catch` 處理器攔截到它，或是腳本結束為止。

### 引發錯誤（`error`、`throw` 與 `return -code error`）

Tcl 提供三種主要的方式來表示錯誤：

- `error message` 會引發一個一般性的錯誤，並附上給定的訊息。
- `throw typeWords message` 會引發帶有結構化錯誤碼的錯誤（以大括號包住、以空格分隔的單字，例如 `{INPUT INVALID_PORT}`），外加一段人類可讀的 `message`。
- `return -code error -errorcode typeWords message` 可直接從程序回傳錯誤，並可選擇附帶中繼資料。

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

當呼叫端需要以程式方式區分特定的錯誤類別時，就使用 `throw`（或 `return -code error -errorcode ...`）。

### 使用 `try` 進行結構化處理

`try` 指令會求值一段主體，並分派到 `trap`、`on` 與 `finally` 子句：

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

- `trap pattern {msgVar}` 會比對 `-errorcode` 以 `pattern` 開頭的錯誤（例如`trap {INPUT}`會比對到`{INPUT INVALID_PORT}`）。
  這些子句會依序檢查，所以請把較具體的模式放在較一般的模式前面。
- `on code {msgVar}` 會依回傳碼比對（`ok`、`error`、`return`、`break`、`continue`或整數）。
  `on error`會攔截任何錯誤，不論它的`-errorcode`是什麼。
- `finally body` 一律會在 `try`（以及任何相符的處理器）結束後執行，不論它是成功還是引發了錯誤。

變數清單`{msgVar}`在不需要訊息時也可以寫成`{}`；若想同時捕捉選項字典，則可寫成`{msgVar optsVar}`（字典會在學習路徑的其他地方討論）。

### 用 `catch` 快速抑制錯誤

對於簡單的檢查，`catch`會求值一段腳本並回傳它的數字回傳碼（`ok`為`0`，`error`為`1`）。
它也會把腳本的結果（或錯誤訊息）存進一個可選的變數：

```tcl
if {[catch {expr {1 / 0}} result] == 1} {
    # caught status 1 (error)
    puts "Failed: $result"
}
# => Failed: divide by zero
```

如果需要多分支的錯誤處理，或想保證清理一定執行，請優先使用 `try` 而不是 `catch`。
