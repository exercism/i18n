# Istruzioni

Elena è la nuova responsabile della qualità di una fabbrica di giornali.
Dato che è appena arrivata in azienda, ha deciso di rivedere alcuni processi della fabbrica per capire cosa si potrebbe migliorare.
Ha scoperto che i tecnici fanno molti controlli di qualità a mano.
Vede una buona opportunità di automazione e chiede a te, sviluppatore freelance, di scrivere un software per monitorare le macchine.

## 1. Controlla il livello di umidità della sala

La tua prima missione è monitorare il livello di umidità della sala di produzione.
Un sensore riporta già l'umidità della sala, in percentuale.

Definisci la procedura `humidity-check`, che riceve la percentuale di umidità.

- Se l'umidità supera 70, solleva un errore con `error`.
  Il suo who deve essere `'humidity-check`, e l'unico irritant deve essere l'umidità.
  Il messaggio è a tua scelta.
- Altrimenti, restituisci `#t`.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Verifica il surriscaldamento

Elena è molto soddisfatta del tuo primo incarico e ti chiede di monitorare la temperatura delle macchine.
Mentre chiacchieri con un tecnico, Greg, scopri che se la temperatura di una macchina supera i 500 °C, i tecnici iniziano a preoccuparsi del surriscaldamento.

Ogni macchina ha un sensore che misura la temperatura interna.
Il sensore è molto delicato e si rompe spesso: a quel punto i tecnici devono sostituirlo.
Un sensore rotto riporta `#f` al posto di una temperatura.

In seguito dovrai reagire in modo diverso ai due problemi, quindi devono sollevare tipi diversi di eccezione.

Definisci la procedura `temperature-check`, che riceve la temperatura.

- Se il sensore è rotto, solleva una violazione di asserzione con `assertion-violation`, usando `'temperature-check` come who.
- Se la temperatura supera 500, solleva un errore con `error`.
  Il suo who deve essere `'temperature-check`, e il suo unico irritant deve essere la temperatura.
- Altrimenti, restituisci `#t`.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Definisci un errore di macchina

Quando una macchina ha problemi, vuoi un'unica eccezione che li segnali tutti.

Definisci il tipo di record `machine-error`, con due campi:

- `humidity-problem`: un simbolo che indica il problema di umidità, oppure `#f` se non c'è;
- `temperature-problem`: un simbolo che indica il problema di temperatura, oppure `#f` se non c'è.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Monitora la macchina

Ora riunisci i controlli.
Definisci la procedura `machine-monitor`, che riceve l'umidità e la temperatura ed esegue entrambi i controlli.

- Il problema di umidità è `'humidity-too-high` se `humidity-check` ha sollevato un errore, e `#f` altrimenti.
- Il problema di temperatura è `'sensor-broken` se `temperature-check` ha sollevato una violazione di asserzione, `'overheating` se ha sollevato un errore, e `#f` altrimenti.
- Se ci sono problemi, solleva un record `machine-error` che li contenga entrambi.
- Se va tutto bene, restituisci `#t`.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
