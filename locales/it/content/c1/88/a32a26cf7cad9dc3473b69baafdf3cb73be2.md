# Istruzioni

Elon ha una collezione di auto radiocomandate, e le modelleremo nel codice. Ogni auto parte con la batteria carica, percorre una distanza fissa ogni volta che premi il pulsante e consuma un po' di carica man mano che va.

Il modulo che scriverai restituisce una sola classe, `RemoteControlCar`.

## 1. Costruisci un'auto

Definisci la classe `RemoteControlCar`.
Il suo costruttore riceve il nome dell'auto.
Un'auto appena creata ha:

- `name`: il nome passato al costruttore.
- `battery`: `100`, la percentuale di carica rimasta.
- `distance`: `0`, il numero di metri percorsi.

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. Guida l'auto

Aggiungi un metodo `drive`.
Ogni chiamata sposta l'auto di `20` metri e consuma l'`1` percento della batteria.

Se la carica rimasta è inferiore a quella consumata da una guida, l'auto non si muove e la batteria non cambia.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. Leggi i display

Aggiungi un metodo `display_distance` che restituisce `Driven <distance> metres`.

Aggiungi un metodo `display_battery` che restituisce `Battery at <battery>%`, oppure `Battery empty` quando la batteria è a `0`.

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. Personalizza un'auto

Fai in modo che il costruttore accetti un secondo argomento opzionale: una tabella con le chiavi `speed` e `drain`.

- `speed` è il numero di metri che l'auto percorre ogni volta che guida.
  Memorizzalo nel campo `speed`.
  Il valore predefinito è `20`.
- `drain` è la percentuale di batteria consumata a ogni guida.
  Memorizzala nel campo `drain`.
  Il valore predefinito è `1`.

Si può omettere una delle due chiavi, oppure l'intera tabella.
Aggiorna `drive` in modo che usi questi campi.

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. Conta le auto

Tieni traccia di quante auto sono state costruite, in una proprietà di classe chiamata `cars_built` che parte da `0`.

Assegna a ogni auto un campo `serial`: la prima auto costruita ha seriale `1`, la seconda ha seriale `2`, e così via.

Aggiungi un metodo `is_newest` che restituisce `true` se dopo questa non è stata costruita nessun'altra auto, e `false` altrimenti.

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. Proteggi l'auto con un PIN

Aggiungi un metodo `set_pin` che memorizza un PIN per l'auto, nonché un metodo `unlock` che riceve un tentativo e restituisce `true` se corrisponde al PIN dell'auto.
`unlock` restituisce `false` se il tentativo è sbagliato, o se non è stato impostato alcun PIN.

Il PIN deve essere privato: non deve essere memorizzato in nessun campo dell'auto né della classe.

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. Fornisci un pulsante del telecomando

Aggiungi un metodo `button` che restituisce una funzione.
Chiamare quella funzione, senza argomenti, guida l'auto su cui è stato chiamato il metodo.

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
