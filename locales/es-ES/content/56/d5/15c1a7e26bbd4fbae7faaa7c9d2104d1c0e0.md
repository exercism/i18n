# Instrucciones

En este ejercicio, vas a implementar funciones auxiliares de formato de registros de diagnóstico y de análisis de códigos de severidad para la canalización de registro de un servicio.

## 1. Formatear una entrada de registro alineada

Implementa `format_entry(code, level, message)`, que formatea una línea de registro como `[<code>] <LEVEL> <message>`:

- `code` es un número entero, formateado para tener al menos 3 dígitos, rellenando con ceros a la izquierda (`%03d`).
- `level` es un string, convertido a mayúsculas y alineado a la izquierda en un campo de 8 caracteres.
- `message` se añade después de un único espacio.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formatear un código de estado hexadecimal

Implementa `format_hex_code(code)`, que formatea un `code` entero como un string hexadecimal en mayúsculas con el prefijo `"0x"` y al menos 2 dígitos hexadecimales:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formatear una medición de latencia

Implementa `format_latency(seconds)`, que formatea un valor numérico `seconds` con 2 decimales seguido de `"s"`:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Analizar un código de severidad en una base dada

Implementa `parse_severity(text, base)`, que analiza el string de enteros `text` en la base indicada por `base` (de `2` a `36`) y devuelve el número analizado (o `nil` si no es válido):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Entrecomillar un mensaje de registro para una salida segura

Implementa `quote_message(message)`, que devuelve `message` entrecomillado y escapado de forma segura como un literal de string de Lua:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
