# Istruzioni

In questo esercizio analizzeremo e ripuliremo file di log piuttosto disordinati usando le espressioni regolari.

Hai cinque attività, ciascuna implementata come procedura.

## 1. Verifica se una riga di log è valida

Implementa la procedura `isValidLine` per verificare se una riga di log inizia con uno dei seguenti prefissi:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Prende una stringa `line` e restituisce `1` se la riga è valida, altrimenti `0`.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Dividi una riga di log su separatori personalizzati

Implementa la procedura `splitLogLine` per dividere una riga di log in un array di parti.
Un separatore inizia con `<`, termina con `>` e ha in mezzo zero o più caratteri tra `*`, `=`, `-` e `~`.

Prende una stringa `line` e restituisce un array di sottostringhe.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Conta le righe con password tra virgolette

Implementa la procedura `countQuotedPasswords` per contare quante righe di log contengono la parola `password` (senza distinzione tra maiuscole e minuscole) tra virgolette doppie.
Altro testo può comparire prima o dopo `password` all'interno delle virgolette.

Prende un array di stringhe `lines` e restituisce il numero intero di righe corrispondenti.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Rimuovi i marcatori di fine riga

Implementa la procedura `removeEndOfLineText` per rimuovere ogni occorrenza di `end-of-line` seguita immediatamente da una o più cifre.

Prende una stringa `line` e restituisce la stringa ripulita.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Etichetta le righe con i nomi utente

Implementa la procedura `tagWithUserName` per individuare le righe che menzionano un utente e anteporre loro `[USR] <username> `.
Una menzione di utente è composta dalla parola `User` seguita da uno o più caratteri di spaziatura e da un nome utente (uno o più caratteri non di spaziatura).

Se `line` non contiene una menzione di utente, restituisci `line` invariata.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
