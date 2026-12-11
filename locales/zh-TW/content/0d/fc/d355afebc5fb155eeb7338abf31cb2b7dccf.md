# 說明

在這個練習中，你會使用正規表達式解析並清理有點凌亂的日誌檔。

你有五個任務，每個任務都要用一個程序來實作。

## 1. 檢查日誌行是否有效

實作`isValidLine`程序，檢查日誌行是否以下列其中一個前綴開頭：

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

它接受一個字串`line`，如果該行有效就回傳`1`，否則回傳`0`。

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. 用自訂分隔符號拆分日誌行

實作`splitLogLine`程序，將日誌行拆成由各個部分組成的陣列。
分隔符號以`<`開頭，以`>`結尾，中間可以有零個或多個`*`、`=`、`-`或`~`字元。

它接受一個字串`line`，回傳由子字串組成的陣列。

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. 計算含有引號密碼的行數

實作`countQuotedPasswords`程序，計算有多少日誌行在雙引號內包含`password`這個字（不區分大小寫）。
引號內`password`的前後可能還有其他文字。

它接受一個由字串組成的陣列`lines`，回傳符合條件的行數（整數）。

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. 移除行尾標記

實作`removeEndOfLineText`程序，移除所有後面緊接著一個或多個數字的`end-of-line`。

它接受一個字串`line`，回傳清理後的字串。

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. 為含有使用者名稱的行加上標記

實作`tagWithUserName`程序，找出有提及使用者的行，並在這些行的開頭加上`[USR] <username> `。
使用者提及由`User`這個字、一個或多個空白字元，以及一個使用者名稱（一個或多個非空白字元）組成。

如果`line`沒有包含使用者提及，就原樣回傳`line`。

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
