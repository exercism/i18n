# Dicas

## Geral

- Define a classe com `oo::class create RemoteControlCar { ... }`.
- Cada objeto tem o seu próprio espaço de nomes, por isso usar `variable` dentro dos corpos de `constructor` e `method` mantém o estado de cada carro separado.
- Consulta o [manual de oo::class do Tcl][class-man], o [manual de my do Tcl][my-man] e o [manual de self do Tcl][self-man] para obteres todos os detalhes.

## 1. Criar um carro telecomandado novo

- Declara `constructor {} { ... }` dentro do corpo da classe `RemoteControlCar`; é executado automaticamente quando crias um carro com `new` ou `create`.
- `variable` aceita um valor inicial opcional (`variable name value`), por isso podes declarar e inicializar cada variável de instância num único comando dentro do construtor.

## 2. Mostrar a distância percorrida

- Os métodos não veem automaticamente as variáveis de instância declaradas no construtor; usa `variable` dentro de `distanceDisplay` para ligar `distance` ao âmbito do método.
- Depois de a ligares, interpola-a na string de apresentação descrita nas instruções.

## 3. Mostrar a percentagem da bateria

- Liga `battery` a `batteryDisplay` com `variable`, tal como fizeste para `distance`.
- Trata primeiro o caso de bateria vazia com uma verificação condicional e, caso contrário, formata a percentagem restante (as chavetas como `${battery}` mantêm o nome da variável claramente separado do `%` final).

## 4. Conduzir o carro

- Liga `battery` e `distance` em `method drive {}` com `variable`.
- Protege as atualizações com `if {$battery > 0}` e usa `incr` para atualizar `distance` e `battery`.

## 5. Indicar o estado e a identidade do objeto

- Dentro de um método, `my` invoca outro método no objeto atual, por isso `status` pode reutilizar `distanceDisplay` e `batteryDisplay` e combinar os resultados.
- Chamado sem argumentos, `self` devolve o nome do comando do objeto atual, que `carName` pode devolver diretamente.

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
