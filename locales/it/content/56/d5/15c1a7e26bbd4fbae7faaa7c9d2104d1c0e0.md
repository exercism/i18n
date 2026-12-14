# Istruzioni

In questo esercizio, implementerai delle funzioni ausiliarie per formattare i log diagnostici e interpretare i codici di gravità per la pipeline di logging di un servizio.

## 1. Formattare una voce di log allineata

Implementa `format_entry(code, level, message)`, che formatta una riga di log come `[<code>] <LEVEL> <message>`:

- `code` è un numero intero, formattato con almeno 3 cifre e con zeri iniziali (`%03d`).
- `level` è una stringa, convertita in maiuscolo e allineata a sinistra in un campo di 8 caratteri.
- `message` viene aggiunto dopo un singolo spazio.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formattare un codice di stato esadecimale

Implementa `format_hex_code(code)`, che formatta un `code` intero come stringa esadecimale in maiuscolo con prefisso `"0x"` e almeno 2 cifre esadecimali:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formattare una misura di latenza

Implementa `format_latency(seconds)`, che formatta un valore numerico `seconds` con 2 cifre decimali seguite da `"s"`:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Interpretare un codice di gravità in una base data

Implementa `parse_severity(text, base)`, che interpreta la stringa intera `text` nella base indicata da `base` (da `2` a `36`) e restituisce il numero ottenuto (oppure `nil` se non è valido):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Mettere tra virgolette un messaggio di log per un output sicuro

Implementa `quote_message(message)`, che restituisce `message` racchiuso tra virgolette e con i caratteri di escape, come letterale di stringa Lua:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
