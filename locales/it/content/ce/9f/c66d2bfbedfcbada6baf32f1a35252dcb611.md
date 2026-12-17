# Istruzioni

Da aspirante maga, Elyse deve esercitarsi sulle basi.
Ha una pila di carte che vuole manipolare.

Per rendere le cose un po' più semplici, usa solo le carte da 1 a 10, così la sua pila di carte può essere rappresentata da un vettore di numeri.
La posizione di una carta è il suo indice nel vettore: la posizione 0 è il *fondo* della pila, mentre l'ultima posizione è la *cima*.

## 1. Recupera una carta da una pila

Per prendere una carta, definisci la procedura `get-card`, che prende una pila e una posizione.
Restituisce la carta in quella posizione.

```scheme
(get-card '#(1 2 4 1) 2)
; => 4
```

## 2. Sostituisci una carta nella pila

Fai un po' di gioco di prestigio: definisci la procedura `set-card!`, che prende una pila, una posizione e una carta sostitutiva.
Modifica la pila, mettendo la carta sostitutiva in quella posizione.
Il valore restituito non ha importanza.

```scheme
(define stack (vector 1 2 4 1))
(set-card! stack 2 6)
stack
; => #(1 2 6 1)
```

## 3. Evoca una pila di carte

Fai apparire le carte dal nulla: definisci la procedura `make-stack`, che prende una carta e un conteggio.
Restituisce una nuova pila che contiene quel numero di copie della carta.

```scheme
(make-stack 7 3)
; => #(7 7 7)
```

## 4. Incanta la pila

L'incantesimo preferito di Elyse raddoppia il valore di ogni carta.
Definisci la procedura `enchant`, che prende una pila.
Restituisce una nuova pila con il valore di ogni carta raddoppiato e lascia invariata la pila originale.

```scheme
(enchant '#(1 2 4 1))
; => #(2 4 8 2)
```

## 5. Scambia le carte in cima e in fondo

Definisci la procedura `swap-top-and-bottom!`, che prende una pila con almeno una carta.
Modifica la pila scambiando la carta in cima con quella in fondo e lascia le altre dove sono.
Il valore restituito non ha importanza.

```scheme
(define stack (vector 5 9 7 1))
(swap-top-and-bottom! stack)
stack
; => #(1 9 7 5)
```

## 6. Trova una carta

Definisci la procedura `find-card`, che prende una pila e una carta.
Restituisce la posizione della carta, oppure `#f` se la carta non è nella pila.
Se la carta compare più di una volta, restituisce la posizione più bassa.

```scheme
(find-card '#(5 9 7 1) 7)
; => 2

(find-card '#(5 9 7 1) 10)
; => #f
```

## 7. Somma la pila

Definisci la procedura `stack-total`, che prende una pila.
Restituisce la somma di tutte le carte nella pila, oppure 0 per una pila vuota.

```scheme
(stack-total '#(1 2 4 1))
; => 8
```
