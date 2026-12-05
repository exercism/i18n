# 陣列

Tcl 的陣列是關聯式雜湊表（字串鍵對應到值），實作在變數層級。
每個元素`arr(key)`的行為就像一個獨立的變數：你可以直接對它`set`、`append`、`lappend`、`incr`和`unset`。

## 陣列語法與鍵的替換

在`$arr(key)`或`set arr(key) value`裡，Tcl 會對`key`執行變數替換與指令替換，但不會做單字分割：

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

避免在括號內為鍵加上引號（`$qty("red apple")`查詢的鍵名會真的包含雙引號字元！）。
如果你想在字母或數字前面緊接著插入某個陣列元素，請把整個參照用大括號包起來：`${qty(red apple)}kg`。

## 核心`array`子命令

- `array set arrName list`：從長度為偶數的鍵值清單填入`arrName`。若`arrName`還不存在，呼叫`array set arrName {}`會建立一個空陣列。
- `array get arrName ?pattern?`：將符合的項目匯出成扁平的鍵值清單（順序不保證）。
- `array names arrName ?mode? ?pattern?`：回傳符合的鍵（`-exact`、`-glob`或`-regexp`；預設為`-glob`）。
- `array size arrName`：回傳元素個數（若`arrName`不存在則為`0`）。
- `array exists arrName`：若`arrName`是陣列就回傳`1`；若它是純量或不存在則回傳`0`。
- `array unset arrName ?pattern?`：刪除符合的元素；省略`pattern`時則刪除整個陣列變數。
- `array default set arrName value`（Tcl 9 / 8.7）：設定預設值，當透過`$arrName(missing)`讀取不存在的鍵時就會回傳這個值。

## 用`parray`除錯與全域`env`陣列

`parray arrName ?pattern?`會把`arrName`中每個符合的元素依鍵排序後印到標準輸出，在`tclsh`裡互動除錯時很方便。

Tcl 透過內建的全域陣列`env`提供行程的環境變數：

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

修改`env(VAR)`會更新由 Tcl 啟動的子行程所繼承的環境。

## 傳遞陣列，以及在`array`與`dict`之間做選擇

因為陣列不是值，你不能寫`return $myArray`，也不能把`$myArray`當成程序的引數傳遞。
你可以改用下列其中一種做法：

1. 用`array get`和`array set`在陣列與清單／字典之間轉換，或者
2. 傳入陣列的**名稱**，並在被呼叫的程序裡用`upvar`將它連結起來。

在現代 Tcl（8.5+ 與 9.x）中，若結構化資料要以傳值方式在程序之間流動，或需要巢狀結構，請優先使用`dict`；至於區域的可變表格、`env`，或以變數為基礎的綁定（例如 `-textvariable` 或 `vwait`），則使用`array`。
