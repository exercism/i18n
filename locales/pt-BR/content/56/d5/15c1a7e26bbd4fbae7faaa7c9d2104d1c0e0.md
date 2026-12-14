# Instruções

Neste exercício, você vai implementar auxiliares de formatação de logs de diagnóstico e de análise de códigos de gravidade para o pipeline de logs de um serviço.

## 1. Formatar uma entrada de log alinhada

Implemente `format_entry(code, level, message)`, que formata uma linha de log como `[<code>] <LEVEL> <message>`:

- `code` é um inteiro, formatado com pelo menos 3 dígitos e zeros à esquerda (`%03d`).
- `level` é uma string, convertida para maiúsculas e alinhada à esquerda em um campo de 8 caracteres.
- `message` é anexada após um único espaço.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formatar um código de status hexadecimal

Implemente `format_hex_code(code)`, que formata um `code` inteiro como uma string hexadecimal maiúscula com prefixo `"0x"` e pelo menos 2 dígitos hexadecimais:

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formatar uma medição de latência

Implemente `format_latency(seconds)`, que formata um valor numérico `seconds` com 2 casas decimais e seguido de `"s"`:

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Analisar um código de gravidade em uma base informada

Implemente `parse_severity(text, base)`, que analisa a string `text` como um inteiro na base `base` (de `2` a `36`) e retorna o número analisado (ou `nil` se for inválido):

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Colocar uma mensagem de log entre aspas para saída segura

Implemente `quote_message(message)`, que retorna `message` com aspas e escape seguros como um literal de string Lua:

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
