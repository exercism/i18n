# Suggerimenti

## In generale

- Le posizioni partono da 0, quindi la carta in cima a una pila di lunghezza `n` si trova alla posizione `n - 1`.
- Una procedura il cui nome termina con `!` modifica la pila che riceve, e il suo valore restituito non ha importanza.
- La sezione [Vettori][ref-r6rs-vectors] di R6RS descrive ogni procedura per vettori.

## 1. Recupera una carta da una pila

- Una procedura restituisce l'elemento che si trova a un indice.

## 2. Scambia una carta nella pila

- Una procedura modifica l'elemento a un indice, sul posto.

## 3. Evoca una pila di carte

- Una delle procedure che creano un vettore accetta una lunghezza e un valore con cui riempirlo.
  Controlla l'ordine dei suoi argomenti.

## 4. Incanta la pila

- Quale procedura crea un nuovo vettore chiamando una procedura su ogni elemento di un altro?

## 5. Scambia la carta in cima con quella in fondo

- Una volta impostata una delle due posizioni, la carta che c'era non c'è più, quindi salvala prima.
- `let` o `let*` possono dare un nome alla posizione in cima e alla carta salvata.

## 6. Trova una carta

- Un `let` con nome può scorrere le posizioni, partendo da 0.
- Il ciclo deve potersi fermare in due modi: quando trova la carta e quando esaurisce le posizioni.
  Controlla prima se le posizioni sono esaurite, così che `vector-ref` non riceva mai una posizione oltre la fine.

## 7. Somma gli elementi della pila

- Un vettore può essere trasformato in una lista, e il [concetto di procedure di ordine superiore][concept-higher-order-procedures] ha mostrato alcuni modi per sommare una lista.

[ref-r6rs-vectors]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.13
[concept-higher-order-procedures]: https://exercism.org/tracks/scheme/concepts/higher-order-procedures
