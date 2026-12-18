# Acerca de

## Valores predeterminados

Un parámetro puede tener un valor predeterminado.
Escríbelo después del tipo del parámetro, con `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Cuando omites un argumento que tiene un valor predeterminado, Lean usa el valor predeterminado.
Aquí, `scoreWithBonus 5` es lo mismo que `scoreWithBonus 5 1`.

Los argumentos se siguen pasando en orden.
Por eso solo puedes omitir argumentos con valor predeterminado que estén al final de una llamada.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Argumentos con nombre

También puedes pasar un argumento usando el nombre de su parámetro, escrito `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Esta llamada conserva el `width` predeterminado, pero establece `height`.
Con solo argumentos posicionales, no habría forma de saltarte `width`.

Los argumentos con nombre se pueden dar en cualquier orden y se pueden mezclar con los posicionales.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Los argumentos con nombre también hacen que una llamada sea más fácil de leer, porque dicen qué significa cada valor.
