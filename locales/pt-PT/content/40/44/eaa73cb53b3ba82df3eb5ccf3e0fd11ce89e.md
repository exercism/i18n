# Arrays

Os arrays em Tcl são tabelas de hash associativas (chave de string para valor) implementadas ao nível da variável.
Cada elemento `arr(key)` comporta-se como uma variável individual: podes fazer `set`, `append`, `lappend`, `incr` e `unset` diretamente sobre ele.

## Sintaxe dos arrays e substituição de chaves

Dentro de `$arr(key)` ou `set arr(key) value`, o Tcl faz substituição de variáveis e de comandos sobre `key`, mas não faz divisão de palavras:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Evita pôr as chaves entre aspas dentro dos parênteses (`$qty("red apple")` procura uma chave cujo nome inclui literalmente os carateres de aspas duplas!).
Se quiseres interpolar um elemento de array imediatamente antes de letras ou algarismos, envolve a referência completa em chavetas: `${qty(red apple)}kg`.

## Subcomandos principais de `array`

- `array set arrName list` -- preenche `arrName` a partir de uma lista de pares chave-valor de comprimento par. Chamar `array set arrName {}` cria um array vazio se `arrName` ainda não existir.
- `array get arrName ?pattern?` -- exporta as entradas correspondentes como uma lista simples de pares chave-valor (a ordem não é especificada).
- `array names arrName ?mode? ?pattern?` -- devolve as chaves correspondentes (`-exact`, `-glob` ou `-regexp`; por omissão `-glob`).
- `array size arrName` -- devolve o número de elementos (`0` se `arrName` não existir).
- `array exists arrName` -- devolve `1` se `arrName` for um array, `0` se for um escalar ou não existir.
- `array unset arrName ?pattern?` -- elimina os elementos correspondentes, ou elimina a variável array completa quando `pattern` é omitido.
- `array default set arrName value` (Tcl 9 / 8.7) -- define um valor por omissão devolvido quando se lê uma chave inexistente através de `$arrName(missing)`.

## Depurar com `parray` e o array global `env`

`parray arrName ?pattern?` imprime para a saída padrão cada elemento correspondente de `arrName`, ordenado por chave -- útil durante a depuração interativa no `tclsh`.

O Tcl expõe as variáveis de ambiente do processo através do array global incorporado `env`:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Modificar `env(VAR)` atualiza o ambiente herdado pelos processos filhos lançados a partir do Tcl.

## Passar arrays e escolher entre `array` e `dict`

Como os arrays não são valores, não podes escrever `return $myArray` nem passar `$myArray` como argumento de um procedimento.
Em alternativa, podes:

1. Converter entre array e lista/dict com `array get` e `array set`, ou
2. Passar o **nome** do array e ligá-lo no procedimento chamado com `upvar`.

No Tcl moderno (8.5+ e 9.x), dá preferência a `dict` para dados estruturados que circulam entre procedimentos por valor ou que precisam de aninhamento, e usa `array` para tabelas locais mutáveis, para o `env` ou para ligações suportadas por variáveis (como `-textvariable` ou `vwait`).
