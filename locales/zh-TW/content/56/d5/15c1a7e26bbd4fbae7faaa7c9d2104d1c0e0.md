# 指令

在這個練習中，你會為某個服務的日誌處理流程，實作診斷日誌的格式化與嚴重性代碼的解析輔助函式。

## 1. 格式化對齊的日誌項目

實作 `format_entry(code, level, message)`，把一行日誌格式化為 `[<code>] <LEVEL> <message>`：

- `code` 是整數，至少格式化為 3 位數，不足時補前導零（`%03d`）。
- `level` 是字串，會轉成大寫，並在 8 個字元的欄位中靠左對齊。
- `message` 會接在一個空格之後。

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. 格式化十六進位的狀態碼

實作 `format_hex_code(code)`，把整數 `code` 格式化為以 `"0x"` 為前綴的大寫十六進位字串，且至少包含 2 個十六進位數字：

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. 格式化延遲測量值

實作 `format_latency(seconds)`，把數值 `seconds` 格式化為小數點後 2 位，並在後面接上 `"s"`：

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. 以指定進位解析嚴重性代碼

實作 `parse_severity(text, base)`，以 `base` 進位（從 `2` 到 `36`）解析整數字串 `text`，並回傳解析出來的數字（若內容無效則回傳 `nil`）：

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. 為日誌訊息加上引號以便安全輸出

實作 `quote_message(message)`，回傳把 `message` 安全地加上引號並轉義後的 Lua 字串常值：

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
