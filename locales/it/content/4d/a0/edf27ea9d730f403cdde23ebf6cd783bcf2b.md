# Informazioni

## Valori predefiniti

Un parametro può avere un valore predefinito.
Si scrive dopo il tipo del parametro, con `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Quando ometti un argomento che ha un valore predefinito, Lean usa quello predefinito.
Qui, `scoreWithBonus 5` equivale a `scoreWithBonus 5 1`.

Gli argomenti vengono comunque passati in ordine.
Quindi puoi omettere gli argomenti che hanno un valore predefinito solo alla fine di una chiamata.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Argomenti con nome

Puoi anche passare un argomento indicando il nome del suo parametro, scritto `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Questa chiamata mantiene il valore predefinito di `width`, ma imposta `height`.
Con i soli argomenti posizionali non ci sarebbe modo di saltare `width`.

Gli argomenti con nome possono essere indicati in qualsiasi ordine e mescolati con quelli posizionali.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Gli argomenti con nome rendono anche una chiamata più facile da leggere, perché dicono cosa significa ogni valore.
