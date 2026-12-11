# Informazioni

La maggior parte dei linguaggi restituisce un solo valore da una funzione.
Per restituirne diversi, li impacchetta in una tupla, in un array o in un oggetto, che chi chiama poi scompatta.

Anche Scheme può farlo, con una lista o una coppia.
Ma può anche restituire più valori direttamente, senza costruire una struttura dati che li contenga.
I valori arrivano come valori separati, e chi chiama dà un nome a ciascuno.

## Restituire più valori

`values` restituisce tutti i suoi argomenti, come valori separati:

```scheme
(define (min-max a b c)
  (values (min a b c) (max a b c)))

(min-max 3 1 4)  ; => 1 and 4
```

Al REPL, sia Guile sia Chez Scheme stampano ogni valore su una riga a sé.
In Guile, appaiono così:

```text
$1 = 1
$2 = 4
```

`(values x)` con un solo argomento equivale a `x`, mentre `(values)` senza argomenti non restituisce alcun valore.

## Ricevere più valori

Una chiamata a una procedura che restituisce più valori non si può usare dove ci si aspetta un solo valore, per esempio come argomento di un'altra procedura o dentro un `let`.
Al loro posto, R6RS ha delle forme che li ricevono.

### `let-values`

`let-values` è come `let`, ma ogni associazione ha una lista di nomi, uno per ogni valore:

```scheme
(let-values (((lo hi) (min-max 3 1 4)))
  (- hi lo))
; => 3
```

Fai attenzione alle parentesi.
Le associazioni sono una lista, come in `let`; ogni associazione è una lista con i nomi e l'espressione; e anche i nomi sono una lista.
Quindi una singola associazione inizia con tre parentesi aperte.

Le associazioni possono essere più d'una, e ognuna può avere un numero qualsiasi di nomi:

```scheme
(let-values (((a b) (values 1 2))
             ((c) (values 3)))
  (list a b c))
; => (1 2 3)
```

Come nei parametri di una `lambda`, dal [concetto Lambda][concept-lambda], un punto prima dell'ultimo nome raccoglie i valori restanti in una lista, e un unico nome senza parentesi li raccoglie tutti:

```scheme
(let-values (((first . rest) (values 1 2 3)))
  (list first rest))
; => (1 (2 3))

(let-values ((all (values 1 2 3)))
  all)
; => (1 2 3)
```

Il numero dei nomi deve corrispondere al numero dei valori, a meno che non ci sia un punto.
Troppi o troppo pochi valori danno un errore, sia in Guile sia in Chez Scheme:

```scheme
(let-values (((a b) (values 1 2 3)))
  (list a b))
; error: wrong number of values
```

### `let*-values`

`let-values` calcola tutte le espressioni prima di associare qualsiasi nome, come `let`.
`let*-values` le associa una alla volta, come `let*`, così le espressioni successive possono usare i nomi precedenti:

```scheme
(let*-values (((q r) (div-and-mod 17 5))
              ((total) (values (+ q r))))
  (list q r total))
; => (3 2 5)
```

### `call-with-values`

`call-with-values` è la forma di base su cui sono costruite le altre.
Prende due procedure: un «produttore», che chiama senza argomenti, e un «consumatore», che chiama passandogli come argomenti i valori restituiti dal produttore:

```scheme
(call-with-values (lambda () (values 1 2)) +)        ; => 3
(call-with-values (lambda () (min-max 3 1 4)) list)  ; => (1 4)
```

Passare `list` come consumatore è un modo rapido per vedere tutti i valori che una procedura restituisce.
Di solito `let-values` è più facile da leggere, perché i nomi stanno accanto ai valori.

## Procedure predefinite che restituiscono più valori

R6RS ne ha alcune.
`partition` viene dal [concetto Procedure di ordine superiore][concept-higher-order-procedures], e `hashtable-entries` dal [concetto Tabelle hash][concept-hash-tables].

| Procedura            | Restituisce                                                  | Esempio                        |
| -------------------- | -------------------------------------------------------- | ------------------------------ |
| `div-and-mod`        | i risultati di `div` e `mod`                             | `(div-and-mod 17 5)` → 3, 2    |
| `div0-and-mod0`      | i risultati di `div0` e `mod0`                           | `(div0-and-mod0 17 5)` → 3, 2  |
| `exact-integer-sqrt` | la radice quadrata intera, e quello che avanza           | `(exact-integer-sqrt 17)` → 4, 1 |
| `partition`          | gli elementi che superano un test, e quelli che non lo superano    | `(partition even? '(1 2 3))` → `(2)`, `(1 3)` |
| `hashtable-entries`  | le chiavi di una tabella hash, e i valori nello stesso ordine | due vettori                  |

`div-and-mod` restituisce in un'unica chiamata i risultati di `div` e `mod`, dal [concetto Numeri][concept-numbers].
Calcolarli entrambi in una volta costa meno che chiamare `div` e `mod` separatamente.

```scheme
(let-values (((q r) (div-and-mod -17 5)))
  (list q r))
; => (-4 3), since -17 = 5 × -4 + 3
```

`exact-integer-sqrt` restituisce il più grande numero intero il cui quadrato non supera il suo argomento, insieme alla differenza:

```scheme
(let-values (((s r) (exact-integer-sqrt 17)))
  (list s r))
; => (4 1), since 17 = 4 × 4 + 1
```

## Valori o una lista?

Restituire più valori dice a chi legge che la procedura ne restituisce sempre esattamente quel numero, ognuno con un significato proprio.
Una lista dice che possono essere un numero qualsiasi, tutti dello stesso tipo.

I valori evitano anche di costruire una lista solo per smontarla di nuovo.

Ma i valori non si possono memorizzare, mettere in una lista né passare come un unico argomento.
Quando i risultati vanno tenuti insieme, come in una tabella di risultati, restituisci una lista o un record, dal [concetto Record][concept-records].

Per trasformare i valori in una lista, usa `list` come consumatore di `call-with-values`.
Per trasformare una lista in valori, usa `apply`, dal [concetto Procedure di ordine superiore][concept-higher-order-procedures], insieme a `values`:

```scheme
(call-with-values (lambda () (apply values '(1 2 3))) list)  ; => (1 2 3)
```

## Dove Guile e Chez Scheme differiscono

R6RS dice che restituire più valori dove ne è atteso uno è un errore, ma lascia le implementazioni libere di comportarsi come preferiscono.

Guile tiene silenziosamente il primo valore e scarta gli altri:

```scheme
(list (values 1 2))  ; Guile: => (1)
```

Chez Scheme segnala un errore:

```scheme
(list (values 1 2))  ; Chez Scheme: error, returned two values to single value return context
```

Quindi del codice che gira in Guile può fallire in Chez Scheme.
Non fare affidamento sul comportamento di Guile: ricevi i valori con `let-values` o `call-with-values`.

Nel mezzo di un corpo, dove il risultato viene buttato via, più valori vanno bene in entrambi:

```scheme
(begin (values 1 2) 'done)  ; => done
```

## Oltre R6RS

`define-values` definisce un nome per ogni valore, al livello superiore o all'inizio di un corpo:

```scheme
(define-values (lo hi) (min-max 3 1 4))
lo  ; => 1
hi  ; => 4
```

Funziona sia in Guile sia in Chez Scheme, e fa parte di R7RS, una versione successiva dello standard Scheme, ma non di R6RS.

`receive`, da [SRFI-8][web-srfi-8], associa i valori di una singola espressione:

```scheme
(receive (lo hi) (min-max 3 1 4)
  (- hi lo))
; => 3
```

Guile richiede `(use-modules (srfi srfi-8))` prima, e Chez Scheme non ce l'ha.

## Per approfondire

- [Control features][ref-r6rs-control] in R6RS, per `values` e `call-with-values`, e [Binding constructs][ref-r6rs-binding] per `let-values` e `let*-values`.
- [Multiple Values][web-tspl-values] in The Scheme Programming Language.
- [Multiple Values][ref-guile-values] nel manuale di Guile.

[ref-r6rs-control]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.15
[ref-r6rs-binding]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.6
[ref-guile-values]: https://www.gnu.org/software/guile/manual/html_node/Multiple-Values.html
[web-tspl-values]: https://www.scheme.com/tspl4/control.html#./control:h8
[web-srfi-8]: https://srfi.schemers.org/srfi-8/srfi-8.html
[concept-lambda]: https://exercism.org/tracks/scheme/concepts/lambda
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
[concept-hash-tables]: https://exercism.org/tracks/scheme/concepts/hash-tables
[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
[concept-records]: https://exercism.org/tracks/scheme/concepts/records
