# Istruzioni

In questo esercizio elaboreremo le righe di un file di log.

Ogni riga di log è una stringa in questa forma:

```text
[<LEVEL>]: <MESSAGE>
```

Ci sono tre livelli di log:

- `INFO`
- `WARNING`
- `ERROR`

Tutte le stringhe di questo esercizio usano solo caratteri ASCII e gli unici spazi bianchi al loro interno sono spazi.

Il file `log_levels.f90` dichiara già tutte e tre le funzioni, ma ciascuna restituisce una stringa vuota.
Sostituisci ogni segnaposto con il codice.
Ogni funzione accetta un argomento, `line` (la riga di log), di tipo `character(len=*)`, e restituisce una stringa lunga esattamente quanto necessario.

## 1. Ottieni il messaggio da una riga di log

Completa la funzione `message`, che restituisce il messaggio da una riga di log:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Rimuovi gli eventuali spazi all'inizio e alla fine del messaggio:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

Il messaggio stesso può contenere due punti.

## 2. Ottieni il livello di log da una riga di log

Completa la funzione `log_level`, che restituisce il livello di log da una riga di log, senza le parentesi quadre:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Riformatta una riga di log

Completa la funzione `reformat`, che restituisce il messaggio, seguito da uno spazio e dal livello di log tra parentesi:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
