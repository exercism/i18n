# Instruções

Elon tem uma coleção de carrinhos de controle remoto, e você vai modelá-los em código.
Todo carro começa com a bateria cheia, percorre uma distância fixa cada vez que você aperta o botão e vai gastando um pouco de energia enquanto anda.

Seu módulo retorna uma classe, `RemoteControlCar`.

## 1. Construa um carro

Defina a classe `RemoteControlCar`.
O construtor da classe recebe o nome do carro.
Um carro novo tem:

- `name`: o nome informado ao construtor.
- `battery`: `100`, a porcentagem de energia restante.
- `distance`: `0`, o número de metros percorridos.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Dirija o carro

Adicione um método `drive`.
Cada chamada move o carro `20` metros e usa `1` por cento da bateria.

Se a bateria tiver menos energia restante do que uma chamada de `drive` consome, o carro não anda e a bateria não muda.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Leia os visores

Adicione um método `display_distance` que retorna `Driven <distance> metres`.

Adicione um método `display_battery` que retorna `Battery at <battery>%`, ou `Battery empty` quando a bateria está em `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personalize um carro

Deixe o construtor receber um segundo argumento opcional: uma tabela com as chaves `speed` e `drain`.

- `speed` é o número de metros que o carro percorre cada vez que anda.
  Armazene-o no campo `speed`.
  O padrão é `20`.
- `drain` é a porcentagem da bateria que cada movimentação consome.
  Armazene-a no campo `drain`.
  O padrão é `1`.

Qualquer uma das chaves, ou a tabela inteira, pode ser omitida.
Atualize `drive` para usar esses campos.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Conte os carros

Acompanhe quantos carros foram construídos em uma propriedade de classe chamada `cars_built`, que começa em `0`.

Dê a cada carro um campo `serial`: o primeiro carro construído tem serial `1`, o segundo tem serial `2`, e assim por diante.

Adicione um método `is_newest` que retorna `true` se nenhum carro tiver sido construído depois deste, e `false` caso contrário.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Proteja o carro com um PIN

Adicione um método `set_pin` que armazena um PIN para o carro, e um método `unlock` que recebe uma tentativa e retorna `true` se ela corresponder ao PIN do carro.
`unlock` retorna `false` se a tentativa estiver errada, ou se nenhum PIN tiver sido definido.

O PIN deve ser privado: não pode ser armazenado em nenhum campo do carro nem da classe.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Entregue um botão remoto

Adicione um método `button` que retorna uma função.
Chamar essa função, sem argumentos, move o carro em que o método foi chamado.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
