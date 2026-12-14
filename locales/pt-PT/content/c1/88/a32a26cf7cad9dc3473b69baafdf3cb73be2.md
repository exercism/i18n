# Instruções

O Elon tem uma coleção de carros telecomandados, e vais modelá-los em código.
Todos os carros começam com a bateria cheia, percorrem uma distância fixa cada vez que carregas no botão e vão gastando um pouco de energia pelo caminho.

O teu módulo devolve uma classe, `RemoteControlCar`.

## 1. Construir um carro

Define a classe `RemoteControlCar`.
O construtor recebe o nome do carro.
Um carro novo tem:

- `name`: o nome dado ao construtor.
- `battery`: `100`, a percentagem de energia restante.
- `distance`: `0`, o número de metros percorridos.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Conduzir o carro

Adiciona um método `drive`.
Cada chamada desloca o carro `20` metros e gasta `1` por cento da bateria.

Se a bateria tiver menos energia do que a que uma chamada de `drive` consome, o carro não se move e a bateria não muda.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Ler os visores

Adiciona um método `display_distance` que devolve `Driven <distance> metres`.

Adiciona um método `display_battery` que devolve `Battery at <battery>%`, ou `Battery empty` quando a bateria está a `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personalizar um carro

Deixa o construtor receber um segundo argumento opcional: uma tabela com as chaves `speed` e `drain`.

- `speed` é o número de metros que o carro percorre em cada chamada de `drive`.
  Guarda-o no campo `speed`.
  O valor predefinido é `20`.
- `drain` é a percentagem de bateria que cada chamada de `drive` gasta.
  Guarda-a no campo `drain`.
  O valor predefinido é `1`.

Podes omitir qualquer das chaves, ou a tabela toda.
Atualiza o método `drive` para usar estes campos.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Contar os carros

Mantém o registo de quantos carros foram construídos, numa propriedade de classe chamada `cars_built` que começa em `0`.

Dá a cada carro um campo `serial`: o primeiro carro construído tem o serial `1`, o segundo tem o serial `2`, e assim por diante.

Adiciona um método `is_newest` que devolve `true` se não tiver sido construído nenhum carro depois deste, e `false` caso contrário.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Proteger o carro com um PIN

Adiciona um método `set_pin` que guarda um PIN para o carro, e um método `unlock` que recebe uma tentativa e devolve `true` se corresponder ao PIN do carro.
O `unlock` devolve `false` se a tentativa estiver errada, ou se não tiver sido definido nenhum PIN.

O PIN tem de ser privado: não pode ser guardado em nenhum campo do carro nem da classe.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Distribuir um botão remoto

Adiciona um método `button` que devolve uma função.
Chamar essa função, sem argumentos, conduz o carro sobre o qual o método foi chamado.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
