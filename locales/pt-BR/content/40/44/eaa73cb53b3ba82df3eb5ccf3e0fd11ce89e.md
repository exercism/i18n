# Arrays

No Tcl, arrays são tabelas hash associativas (chave string para valor) implementadas no nível da variável.
Cada elemento `arr(key)` se comporta como uma variável individual: você pode aplicar `set`, `append`, `lappend`, `incr` e `unset` diretamente nele.

## Sintaxe de arrays e substituição de chaves

Dentro de `$arr(key)` ou `set arr(key) value`, o Tcl faz substituição de variáveis e de comandos em `key`, mas não faz separação em palavras:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Evite colocar as chaves entre aspas dentro dos parênteses (`$qty("red apple")` procura uma chave cujo nome inclui literalmente os caracteres de aspas duplas!).
Se você quiser interpolar um elemento de array imediatamente antes de letras ou dígitos, envolva a referência inteira em chaves: `${qty(red apple)}kg`.

## Subcomandos principais de `array`

- `array set arrName list`: preenche `arrName` a partir de uma lista de pares chave-valor de comprimento par. Chamar `array set arrName {}` cria um array vazio se `arrName` ainda não existir.
- `array get arrName ?pattern?`: exporta as entradas correspondentes como uma lista plana de pares chave-valor (a ordem não é especificada).
- `array names arrName ?mode? ?pattern?`: retorna as chaves correspondentes (`-exact`, `-glob` ou `-regexp`; padrão `-glob`).
- `array size arrName`: retorna o número de elementos (`0` se `arrName` não existir).
- `array exists arrName`: retorna `1` se `arrName` for um array, `0` se for um escalar ou não existir.
- `array unset arrName ?pattern?`: exclui os elementos correspondentes ou exclui a variável de array inteira quando `pattern` é omitido.
- `array default set arrName value` (Tcl 9 / 8.7): define um valor padrão retornado ao ler uma chave ausente via `$arrName(missing)`.

## Depuração com `parray` e o array global `env`

`parray arrName ?pattern?` imprime cada elemento correspondente de `arrName`, ordenado por chave, na saída padrão: útil durante a depuração interativa no `tclsh`.

O Tcl expõe variáveis de ambiente do processo por meio do array global `env`:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Modificar `env(VAR)` atualiza o ambiente herdado pelos processos filhos iniciados a partir do Tcl.

## Como passar arrays e escolher entre `array` e `dict`

Como arrays não são valores, você não pode escrever `return $myArray` nem passar `$myArray` como argumento de um procedimento.
Em vez disso, você pode:

1. Converter entre array e lista/dict com `array get` e `array set`, ou
2. Passar o **nome** do array e vinculá-lo no procedimento chamado com `upvar`.

No Tcl moderno (8.5+ e 9.x), prefira `dict` para dados estruturados que são passados por valor entre procedimentos ou precisam de aninhamento, e use `array` para tabelas mutáveis locais, `env` ou vínculos baseados em variáveis (como `-textvariable` ou `vwait`).
