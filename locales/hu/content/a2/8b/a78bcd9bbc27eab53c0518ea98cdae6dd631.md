# Utasítások

Ebben a feladatban naplófájl sorait dolgozod fel.

Minden naplósor egy ilyen formájú string:

```text
[<LEVEL>]: <MESSAGE>
```

Három naplószint létezik:

- `INFO`
- `WARNING`
- `ERROR`

A feladatban szereplő stringekben csak ASCII-karakterek és szóközök fordulnak elő.

A `log_levels.f90` fájl már deklarálja mindhárom függvényt, de mindegyik üres stringet ad vissza.
Minden helyőrzőt cserélj a saját kódodra.
Minden függvény egyetlen argumentumot kap, a `line` naplósort, `character(len=*)` típusban, és pontosan olyan hosszú stringet ad vissza, amilyenre szükség van.

## 1. Az üzenet kinyerése egy naplósorból

Fejezd be a `message` függvényt, amely egy naplósorból adja vissza az üzenetet:

```fortran
message("[ERROR]: Invalid operation")
! => "Invalid operation"
```

Távolíts el minden szóközt az üzenet elejéről és végéről:

```fortran
message("[WARNING]:   Disk almost full  ")
! => "Disk almost full"
```

Az üzenet maga is tartalmazhat kettőspontot.

## 2. A naplószint kinyerése egy naplósorból

Fejezd be a `log_level` függvényt, amely egy naplósor naplószintjét adja vissza, a zárójelek nélkül:

```fortran
log_level("[ERROR]: Invalid operation")
! => "ERROR"
```

## 3. Naplósor újraformázása

Fejezd be a `reformat` függvényt, amely az üzenetet adja vissza, utána egy szóközt és zárójelben a naplószintet:

```fortran
reformat("[INFO]: Operation completed")
! => "Operation completed (INFO)"
```
