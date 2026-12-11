# Istruzioni

In città ha aperto un nuovo circolo di poesia e stai pensando di andarci.
Dato che in passato ci sono stati degli incidenti, il circolo ha una politica di accesso molto particolare che devi padroneggiare prima di provare a entrare.

Al circolo di poesia ci sono due porte, una d'ingresso e una sul retro, ed entrambe sono sorvegliate.
Per entrare, dovrai capire qual è la parola d'ordine del giorno.

La parola d'ordine si basa sempre su una poesia e si ricava in due passaggi:

1. Il guardiano reciterà la poesia, un verso alla volta, e tu dovrai rispondere con una lettera appropriata di quel verso.
2. A questo punto il guardiano ti dirà tutte le lettere con cui hai risposto, in una volta sola, e tu dovrai trascriverle su un foglio in un formato specifico.

I dettagli del procedimento dipendono da quale porta stai cercando di aprire.

## 1. Ottenere la prima lettera di una frase

Per determinare le lettere della parola d'ordine della porta d'ingresso, devi rispondere con la prima lettera di ogni verso della poesia che il guardiano ti recita.

Per ottenere una parola d'ordine carina, i membri del circolo di poesia amano usare poesie **acrostiche**.
Questo significa che la prima lettera di ogni frase forma una parola.
Ecco un esempio di uno dei loro scrittori preferiti, Michael Lockwood:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando il guardiano recita `Stands so high`, tu rispondi con `S`.
Quando il guardiano recita `Huge hooves too`, tu rispondi con `H`.

Definisci la procedura `frontDoorResponse`, che prende un verso della poesia come argomento e restituisce il primo carattere di quel verso.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Mettere in maiuscolo una parola

Ora che hai tutte le lettere giuste, per ottenere la parola d'ordine della porta d'ingresso ti basta scrivere la parola con le maiuscole corrette.

Definisci la procedura `frontDoorPassword`, che accetta una stringa (le lettere che hai trovato nel compito 1, messe insieme) e la restituisce con le maiuscole corrette: il primo carattere in maiuscolo e tutti i caratteri restanti in minuscolo.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Ottenere l'ultima lettera di una frase

Per determinare le lettere della parola d'ordine della porta sul retro, devi rispondere con l'ultima lettera di ogni verso della poesia che il guardiano ti recita.

I membri del circolo di poesia sono davvero astuti.
La poesia di prima è anche **telestica**, il che significa che anche l'ultima lettera di ogni frase forma una parola:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando il guardiano recita `Stands so high`, tu rispondi con `h`.
Quando il guardiano recita `Huge hooves too`, tu rispondi con `o`.

Nota che a volte il guardiano fa delle pause stilistiche (sotto forma di spazi bianchi) all'inizio o alla fine di un verso.
Dovrai ignorare queste pause per ricavare la lettera giusta.

Definisci la procedura `backDoorResponse`, che prende un verso della poesia come argomento e restituisce l'ultimo carattere di quel verso che non sia uno spazio bianco.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Essere gentili

Per entrare nel circolo di poesia dalla porta sul retro, devi essere particolarmente gentile.
Quindi, per ricavare la parola d'ordine, questa volta devi scrivere la parola con le maiuscole corrette e aggiungere `", please"` in fondo.

Definisci la procedura `backDoorPassword`, che accetta una stringa (le lettere che hai trovato nel compito 3, messe insieme) e restituisce la versione cortese della parola d'ordine scritta con le maiuscole corrette.

```tcl
backDoorPassword "horse"
# => Horse, please
```
