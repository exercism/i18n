# 指示

在這個練習中，你會處理日誌檔中的每一行。

每一行日誌都是這種格式的字串：

```text
[<LEVEL>]: <MESSAGE>
```

日誌層級有三種：

- `INFO`
- `WARNING`
- `ERROR`

這個練習裡的所有字串都只使用 ASCII 字元，而且其中的空白只有空格。

`log_levels.f90` 這個檔案已經宣告了全部三個函式，但每個函式都回傳空字串。
請用你自己的程式碼取代每個佔位內容吧。
每個函式都接受一個引數 `line`（也就是那一行日誌），型別是 `character(len=*)`，並回傳一個長度剛好符合需要的字串。

## 1. 取得日誌行中的訊息

完成 `message` 函式，它會回傳日誌行中的訊息：

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

移除訊息開頭和結尾的空白：

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

訊息本身可能包含冒號。

## 2. 取得日誌行的日誌層級

完成 `log_level` 函式，它會回傳日誌行的日誌層級，不包含外面的括號：

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. 重新格式化日誌行

完成 `reformat` 函式，它會回傳訊息，後面接著一個空格，以及放在括號中的日誌層級：

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
