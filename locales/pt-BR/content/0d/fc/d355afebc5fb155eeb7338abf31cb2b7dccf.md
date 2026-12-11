# Instruções

Neste exercício, você vai analisar e limpar arquivos de log meio bagunçados usando expressões regulares.

Você tem cinco tarefas, cada uma implementada como um procedimento.

## 1. Verifique se uma linha de log é válida

Implemente o procedimento `isValidLine` para verificar se uma linha de log começa com um dos seguintes prefixos:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Ele recebe uma string `line` e retorna `1` se a linha for válida, ou `0` caso contrário.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Divida uma linha de log em separadores personalizados

Implemente o procedimento `splitLogLine` para dividir uma linha de log em uma lista de partes.
Um separador começa com `<`, termina com `>` e tem zero ou mais caracteres entre eles, escolhidos entre `*`, `=`, `-` e `~`.

Ele recebe uma string `line` e retorna uma lista de substrings.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Conte linhas com senhas entre aspas

Implemente o procedimento `countQuotedPasswords` para contar quantas linhas de log contêm a palavra `password` (sem diferenciar maiúsculas de minúsculas) dentro de aspas duplas.
Outros textos podem aparecer antes ou depois de `password` dentro das aspas.

Ele recebe uma lista de strings `lines` e retorna a contagem inteira de linhas correspondentes.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Remova os marcadores de fim de linha

Implemente o procedimento `removeEndOfLineText` para remover toda ocorrência de `end-of-line` seguida imediatamente por um ou mais dígitos.

Ele recebe uma string `line` e retorna a string limpa.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Marque linhas com nomes de usuário

Implemente o procedimento `tagWithUserName` para detectar linhas que mencionam um usuário e prefixá-las com `[USR] <username> `.
Uma menção a usuário consiste na palavra `User` seguida por um ou mais caracteres de espaço em branco e por um nome de usuário (um ou mais caracteres que não sejam espaço em branco).

Se `line` não contiver uma menção a usuário, retorne `line` sem alterações.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
