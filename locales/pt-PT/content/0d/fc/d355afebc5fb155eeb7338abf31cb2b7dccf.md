# Instruções

Neste exercício vais analisar e limpar ficheiros de registo um pouco desorganizados, recorrendo a expressões regulares.

Tens cinco tarefas, cada uma implementada como um procedimento.

## 1. Verificar se uma linha de registo é válida

Implementa o procedimento `isValidLine` para verificar se uma linha de registo começa com um dos seguintes prefixos:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Recebe uma string `line` e devolve `1` se a linha for válida, ou `0` caso contrário.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Dividir uma linha de registo por separadores personalizados

Implementa o procedimento `splitLogLine` para dividir uma linha de registo numa lista de partes.
Um separador começa com `<`, termina com `>` e tem, entre eles, zero ou mais carateres de entre `*`, `=`, `-` e `~`.

Recebe uma string `line` e devolve uma lista de substrings.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Contar linhas com palavras-passe entre aspas

Implementa o procedimento `countQuotedPasswords` para contar quantas linhas de registo contêm a palavra `password` (sem distinguir maiúsculas de minúsculas) entre aspas duplas.
Podem aparecer outros textos antes ou depois de `password` dentro das aspas.

Recebe uma lista de strings `lines` e devolve o número inteiro de linhas correspondentes.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Remover marcadores de fim de linha

Implementa o procedimento `removeEndOfLineText` para remover todas as ocorrências de `end-of-line` seguidas imediatamente de um ou mais algarismos.

Recebe uma string `line` e devolve a string limpa.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Etiquetar linhas com nomes de utilizador

Implementa o procedimento `tagWithUserName` para detetar linhas que mencionam um utilizador e acrescentar-lhes o prefixo `[USR] <username> `.
Uma menção de utilizador é composta pela palavra `User`, seguida de um ou mais carateres de espaço e de um nome de utilizador (um ou mais carateres que não sejam espaços).

Se `line` não contiver uma menção de utilizador, devolve `line` sem alterações.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
