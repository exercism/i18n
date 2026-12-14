# Instruções

Neste exercício, vais implementar funções auxiliares de formatação de registos de diagnóstico e de análise de códigos de gravidade para o fluxo de registo de um serviço.

## 1. Formata uma entrada de registo alinhada

Implementa `format_entry(code, level, message)`, que formata uma linha de registo como `[<code>] <LEVEL> <message>`:

- `code` é um número inteiro, formatado com pelo menos 3 algarismos e zeros à esquerda (`%03d`).
- `level` é uma string, convertida para maiúsculas e alinhada à esquerda num campo de 8 carateres.
- `message` é acrescentada após um único espaço.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formata um código de estado hexadecimal

Implementa `format_hex_code(code)`, que formata um número inteiro `code` como uma string hexadecimal em maiúsculas, com o prefixo `"0x"` e pelo menos 2 algarismos hexadecimais:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formata uma medição de latência

Implementa `format_latency(seconds)`, que formata um valor numérico `seconds` com 2 casas decimais, seguido de `"s"`:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Analisa um código de gravidade numa base especificada

Implementa `parse_severity(text, base)`, que analisa a string `text`, que representa um número inteiro, na base `base` (de `2` a `36`) e devolve o número analisado (ou `nil` se for inválido):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Coloca uma mensagem de registo entre aspas para uma saída segura

Implementa `quote_message(message)`, que devolve `message` colocada entre aspas e escapada de forma segura como um literal de string em Lua:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
