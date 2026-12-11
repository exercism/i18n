# Dicas

## Geral

- Defina a classe com `oo::class create RemoteControlCar { ... }`.
- Cada objeto tem o próprio namespace, então usar `variable` dentro dos corpos de `constructor` e de `method` mantém o estado de cada carro separado.
- Consulte o [manual de oo::class do Tcl][class-man], o [manual de my do Tcl][my-man] e o [manual de self do Tcl][self-man] para ver todos os detalhes.

## 1. Crie um carro de controle remoto novinho em folha

- Declare `constructor {} { ... }` dentro do corpo da classe `RemoteControlCar`; ele roda automaticamente quando um carro é criado com `new` ou `create`.
- `variable` aceita um valor inicial opcional (`variable name value`), então você pode declarar e inicializar cada variável de instância em um único comando dentro do construtor.

## 2. Exiba a distância percorrida

- Os métodos não enxergam automaticamente as variáveis de instância declaradas no construtor; use `variable` dentro de `distanceDisplay` para vincular `distance` ao escopo do método.
- Depois de vinculada, interpole o valor na string de exibição descrita nas instruções.

## 3. Exiba a porcentagem da bateria

- Vincule `battery` a `batteryDisplay` com `variable`, assim como você fez com `distance`.
- Trate primeiro o caso de bateria vazia com uma verificação condicional e, nos demais casos, formate a porcentagem restante (chaves como `${battery}` mantêm o nome da variável bem separado do `%` final).

## 4. Dirija o carro

- Vincule `battery` e `distance` em `method drive {}` com `variable`.
- Proteja as atualizações com `if {$battery > 0}` e use `incr` para atualizar `distance` e `battery`.

## 5. Informe o status e a identidade do objeto

- Dentro de um método, `my` chama outro método no objeto atual, então `status` pode reaproveitar `distanceDisplay` e `batteryDisplay` e combinar os resultados.
- Chamado sem argumentos, `self` retorna o nome do comando do objeto atual, que `carName` pode retornar diretamente.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
