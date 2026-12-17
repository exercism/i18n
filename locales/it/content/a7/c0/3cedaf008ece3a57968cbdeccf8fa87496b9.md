# Istruzioni

Un'organizzazione di ricerca si è accorta che alcuni dei suoi ricercatori junior hanno usato metodi non proprio ottimali nelle loro analisi.
Uno di questi metodi consiste nel convertire subito le probabilità in numeri in virgola mobile, prima di fare altri calcoli.

I ricercatori senior preferiscono usare frazioni esatte nei calcoli, che non perdono mai precisione.
Vorrebbero sapere se le abitudini dei ricercatori junior hanno cambiato i risultati dei loro studi.

C'erano due tipi di studio:

- Sono stati eseguiti molti test, ognuno dei quali forniva una probabilità di successo, e poi è stata calcolata la media di queste probabilità.
- Sono stati testati molti eventi indipendenti, e la probabilità che si verifichino tutti è stata calcolata moltiplicando tra loro le rispettive probabilità.

I ricercatori senior ti chiedono di scrivere procedure che mostrino se l'uso dei numeri in virgola mobile ha causato errori di arrotondamento e che, in tal caso, diano il risultato esatto.

## 1. Fornisci il rapporto tra successi e prove

Definisci la procedura `success-ratios`, che prende due array della stessa lunghezza, `successes` e `trials`.
A ogni posizione, `successes` contiene il numero di successi rispetto al numero di prove in `trials`.

Restituisci un array con le frazioni esatte dei successi rispetto alle prove, nello stesso ordine.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Trova le probabilità come numeri in virgola mobile

Definisci la procedura `probabilities`, che prende gli stessi due array.
Restituisce gli stessi rapporti del punto 1, ma come numeri in virgola mobile, come farebbero i ricercatori junior.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Controlla la media delle probabilità

Definisci la procedura `check-mean`, che prende gli stessi due array.

Calcola la media dei rapporti esatti del punto 1 e la media dei numeri in virgola mobile del punto 2.
Per ciascuna, somma i numeri, poi dividi per quanti sono.

Poi converti la media esatta in un numero in virgola mobile e confrontala con la media dei numeri in virgola mobile.

- Se sono uguali, restituisci `#t`.
- Se differiscono, restituisci la media esatta.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Controlla la probabilità di eventi indipendenti

Definisci la procedura `check-probability`, che prende gli stessi due array.

Moltiplica tra loro i rapporti esatti del punto 1 e, separatamente, i numeri in virgola mobile del punto 2.
Poi converti il prodotto esatto in un numero in virgola mobile e confrontalo con il prodotto dei numeri in virgola mobile.

- Se sono uguali, restituisci `#t`.
- Se differiscono, restituisci il prodotto esatto.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Recupera una frazione semplice

Alcuni vecchi report forniscono solo una probabilità come numero in virgola mobile, ad esempio `0.333`, arrotondata a partire da una frazione che i ricercatori non hanno più.
I ricercatori senior vorrebbero recuperare una frazione probabile.

Definisci la procedura `simplest-ratio`, che prende un numero in virgola mobile `probability` e una tolleranza esatta `tolerance`.
Restituisce la frazione esatta più semplice, quella con il denominatore più piccolo, che si trovi entro `tolerance` da `probability`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
