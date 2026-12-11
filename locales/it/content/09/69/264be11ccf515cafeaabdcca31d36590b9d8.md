# Introduzione

Una stringa è una sequenza di **byte**.
Per le normali lettere inglesi, un byte corrisponde a un carattere.
La maggior parte degli altri caratteri, come `é`, `世` o `🌙`, occupa più di un byte.

## Byte e codepoint

Unicode assegna a ogni carattere un numero, chiamato **codepoint**.
`A` è 65, `é` è 233 e `世` è 19990.

**UTF-8** è il modo abituale di memorizzare quei numeri come byte.
Ogni codepoint occupa da uno a quattro byte.

L'operatore `#` e i metodi per le stringhe che già conosci lavorano sui byte, non sui caratteri:

```moonscript
word = "café"

#word          -- 5, because é takes two bytes
word\sub 1, 3  -- "caf"
word\sub 4, 4  -- half of é, which is not valid text
```

`reverse` ha lo stesso problema: inverte i byte, e questo rende illeggibile qualsiasi carattere composto da più byte.

## La libreria `utf8`

La libreria `utf8` integrata in Lua lavora con i codepoint.

`utf8.len` li conta:

```moonscript
utf8.len "café"  -- 4
utf8.len "世界"  -- 2
```

Se la stringa non è UTF-8 valida (per esempio, se un carattere è stato tagliato a metà), `utf8.len` restituisce `nil`.

## Convertire tra caratteri e numeri

`utf8.codepoint text` restituisce il codepoint del primo carattere.
Per leggere un altro carattere, passa come secondo argomento la posizione in byte in cui inizia.
`utf8.char` fa l'operazione inversa e trasforma uno o più numeri in una stringa:

```moonscript
utf8.codepoint "A"       -- 65
utf8.codepoint "é"       -- 233
utf8.codepoint "né", 2   -- 233, the character starting at byte 2
utf8.char 233            -- "é"
utf8.char 72, 105, 19990  -- "Hi世"
```

## Visitare ogni carattere

`utf8.codes` si usa in un ciclo `for`.
A ogni giro fornisce due valori: la posizione in byte in cui inizia un carattere e il suo codepoint:

```moonscript
positions = {}
numbers = {}
for position, code in utf8.codes "né!"
  table.insert positions, position
  table.insert numbers, code
-- positions is {1, 2, 4}
-- numbers is {110, 233, 33}
```

Usa `utf8.char code` per ritrasformare ogni numero in un carattere.
Se non ti serve la posizione, chiamala `_`.

## Trovare i byte di un carattere

Per estrarre una porzione di stringa per caratteri, devi sapere quali byte occupa ciascun carattere.
`utf8.offset text, n` restituisce due numeri: la posizione del primo e dell'ultimo byte del carattere in posizione `n`.
Una funzione MoonScript può restituire più di un valore.
Per tenerli entrambi, scrivi due nomi di variabile separati da una virgola a sinistra di `=`:

```moonscript
text = "né!"

first, last = utf8.offset text, 2  -- first is 2, last is 3
second_char = text\sub first, last  -- "é"
```

Un `n` negativo conta dalla fine, quindi `-1` indica l'ultimo carattere.

Per prendere più caratteri, usa l'inizio del primo e la fine dell'ultimo:

```moonscript
text = "añejo"

start = utf8.offset text, 2
_, finish = utf8.offset text, 4
middle = text\sub start, finish  -- "ñej"
```

Se elenchi una sola variabile, come con `start`, ottieni solo il primo numero.

Se `n` supera di uno il numero di caratteri, `utf8.offset` restituisce comunque un numero: la posizione subito oltre la fine della stringa.
Se `n` è maggiore anche di questo valore, restituisce `nil`.
Per verificare che il carattere in posizione `n` esista davvero, confronta `n` con `utf8.len text`.
