# Utasítások

Ebben a feladatban egy szolgáltatás naplózási folyamatához készítesz diagnosztikai naplóformázó és súlyosságikód-feldolgozó segédfüggvényeket.

## 1. Egy igazított naplóbejegyzés formázása

Készítsd el a `format_entry(code, level, message)` függvényt, amely egy naplósort `[<code>] <LEVEL> <message>` alakban formáz:

- A `code` egy egész szám, amelyet legalább 3 jegyűre formázunk, vezető nullákkal (`%03d`).
- A `level` egy string, amelyet nagybetűssé alakítunk, és egy 8 karakter széles mezőben balra igazítunk.
- A `message`-et egyetlen szóközzel elválasztva fűzöd a sor végére.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Hexadecimális állapotkód formázása

Készítsd el a `format_hex_code(code)` függvényt, amely egy `code` egész számot `"0x"` előtagú, nagybetűs hexadecimális stringgé formáz, legalább 2 hexadecimális jeggyel:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Késleltetésmérés formázása

Készítsd el a `format_latency(seconds)` függvényt, amely egy numerikus `seconds` értéket 2 tizedesjegyre formáz, és az eredmény végére az `"s"` egységet fűzi:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Súlyossági kód feldolgozása adott számrendszerben

Készítsd el a `parse_severity(text, base)` függvényt, amely a `text` stringet egész számként értelmezi a `base` számrendszerben (`2`-től `36`-ig), és visszaadja az értelmezett számot (vagy `nil`-t, ha a bemenet érvénytelen):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Naplóüzenet idézése biztonságos kimenethez

Készítsd el a `quote_message(message)` függvényt, amely a `message`-et biztonságosan idézve és escape-elve adja vissza Lua string literálként:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
