# Suggerimenti

## Generale

- In una classe immutabile non c'è `new`.
  `create` parte da una variabile di tipo `SAME`, che esiste già, come nel `create` dell'introduzione.
- La routine attributo che accetta un valore non modifica la variabile su cui viene chiamata.
  Restituisce un nuovo rilevamento, ed è per questo che è ciò che viene restituito.

## 1. Rilevare un rilevamento

- `%` riporta un numero nell'intervallo, ma `-10 % 360` fa `350` solo perché il `%` di Sather non restituisce mai un valore negativo quando l'operando di destra è positivo.
  Quindi un solo `%` è sufficiente, senza casi particolari per i numeri negativi.
- La postcondizione va tra il tipo di ritorno e `is`, e `result` è il rilevamento che viene restituito.
  Se ne possono leggere i gradi come per qualsiasi attributo.

## 2. Ruotare

- Aggiungi la rotazione ai gradi e crea un nuovo rilevamento dal totale con `#`.
- `create` riporta già il risultato nell'intervallo, quindi non c'è nulla da fare per la rotazione oltre il nord.

## 3. Confrontare

- Una sola riga: confronta i due `degrees`.
- Il tipo dell'argomento è `SAME`, e ne leggi l'attributo nel modo consueto, con un punto.

## 4. Nominare il punto

- Il trucco è spostare di mezzo segmento prima di dividere per la dimensione di un segmento, in modo che la misura parta dal *centro* di ogni punto.
  Poi il `%` per il numero di punti riporta l'estremo superiore dell'intervallo su nord, lasciando 0 per nord, 1 per nord-est e così via.
- Poi un `case` su quel numero, con gli otto nomi, più un `else`, che `case` richiede sempre, anche quando gli otto rami coprono tutti i valori possibili.

## 5. Scriverlo

- `+` unisce i pezzi, ma solo a una stringa si possono aggiungere delle cose.
  Qui il numero viene per primo, quindi serve `.str` per avviare l'unione.
  `"a" + 1` va bene; `1 + "a"` non compila.
- Chiama `point` invece di ricalcolare il nome.
