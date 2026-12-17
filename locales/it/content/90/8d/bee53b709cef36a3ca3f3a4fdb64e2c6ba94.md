# Suggerimenti

## Generale

- Ogni procedura restituisce una procedura, quindi il suo corpo è un `lambda`.
- Il `lambda` può usare i parametri della procedura che lo racchiude: è questo che lo rende una closure.
- Una trasformazione restituisce le nuove coordinate sotto forma di array, quindi estraile di nuovo con `car` per la prima e con il `car` del `cdr` per la seconda.
  L'`about.md` del [concetto di array][concept-lists] mostra `cadr`, una scorciatoia per questa operazione.
- La [sezione R6RS sulle procedure][ref-r6rs-lambda] descrive `lambda`.

## 1. Trasla le coordinate

- Il `lambda` riceve le coordinate del punto, mentre le distanze arrivano dai parametri di `translate2d`.

## 2. Scala le coordinate

- Ha la stessa struttura dell'attività 1, con un calcolo diverso.

## 3. Combina due trasformazioni

- `f` e `g` sono procedure, quindi il `lambda` può chiamarle.
- `g` riceve due numeri, ma `f` restituisce un array di due numeri.
- Un `let` può dare un nome al risultato di `f`, così puoi estrarne le coordinate.

## 4. Mantieni le forme geometriche nell'area di disegno

- `let*` può dare un nome al risultato di `f`, poi a ciascuna delle sue coordinate.
- Un confronto come `<=` può accettare più di due argomenti: in questo modo un controllo di intervallo resta breve.
- Entrambe le coordinate devono trovarsi nell'area di disegno, quindi combina i due controlli con `and`.

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
