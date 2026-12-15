# Suggerimenti

## Generale

- Ogni routine qui restituisce una frazione, quindi ognuna è dichiarata `: FLTD`.
- Anche le costanti nell'aritmetica devono avere lo stesso tipo: un numero intero scritto come `FLTD` ha comunque bisogno del suo `.0d`.

## 1. Salire di un'ottava

- Il doppio della frequenza è una moltiplicazione, con una costante `FLTD`.

## 2. Scendere di un'ottava

- La metà è una divisione. A differenza di `/` sui numeri interi, `/` su `FLTD` conserva la metà.

## 3. A metà strada

- Sommali e dimezza. Le parentesi contano: `/` viene eseguito prima di `+`, quindi senza parentesi attorno alla somma si dimezza solo la seconda frequenza.

## 4. Quanto è fuori tono?

- Sottrai uno all'altro, poi `.abs` per eliminare l'eventuale segno meno.
- Di nuovo le parentesi: `.abs` deve applicarsi all'intera sottrazione, non solo al secondo numero.

## 5. Suddividere la pratica

- I due argomenti sono `INT` e la risposta è `FLTD`, quindi qualcosa deve fare una conversione.
- Converti entrambi con `.fltd` **prima** di dividere. Dividere prima farebbe perdere la frazione, e convertire dopo non può recuperarla.
