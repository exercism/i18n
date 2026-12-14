# Anleitung

In dieser Übung implementierst du Hilfsfunktionen zum Formatieren von Diagnoseprotokollen und zum Einlesen von Schweregrad-Codes für die Logging-Pipeline eines Dienstes.

## 1. Formatiere einen Log-Eintrag mit fester Ausrichtung

Implementiere `format_entry(code, level, message)`, das eine Logzeile im Format `[<code>] <LEVEL> <message>` formatiert:

- `code` ist eine Ganzzahl, die mit mindestens 3 Stellen und führenden Nullen formatiert wird (`%03d`).
- `level` ist ein String, der in Großbuchstaben umgewandelt und in einem Feld von 8 Zeichen linksbündig ausgerichtet wird.
- `message` wird nach einem einzelnen Leerzeichen angehängt.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formatiere einen hexadezimalen Statuscode

Implementiere `format_hex_code(code)`, das eine ganzzahlige `code` als Hexadezimal-String in Großbuchstaben mit dem Präfix `"0x"` und mindestens 2 Hex-Stellen formatiert:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formatiere eine Latenzmessung

Implementiere `format_latency(seconds)`, das einen numerischen Wert `seconds` mit 2 Nachkommastellen gefolgt von `"s"` formatiert:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Parse einen Schweregrad-Code in einer gegebenen Basis

Implementiere `parse_severity(text, base)`, das den ganzzahligen String `text` in der Basis `base` (von `2` bis `36`) parst und die geparste Zahl zurückgibt (oder `nil`, wenn die Eingabe ungültig ist):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Setze eine Log-Nachricht für die sichere Ausgabe in Anführungszeichen

Implementiere `quote_message(message)`, das `message` sicher maskiert und in Anführungszeichen gesetzt als Lua-String-Literal zurückgibt:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
