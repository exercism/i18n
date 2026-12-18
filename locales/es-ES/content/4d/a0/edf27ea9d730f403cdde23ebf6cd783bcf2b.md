# Acerca de

## Valores por defecto

Un parámetro puede tener un valor por defecto.
Escríbelo después del tipo del parámetro, con `:=`.

```lean
def scoreWithBonus (points : Nat) (bonus : Nat := 1) : Nat :=
  points + bonus

#eval scoreWithBonus 5   -- 6
#eval scoreWithBonus 5 3 -- 8
```

Cuando omites un argumento que tiene un valor por defecto, Lean usa el valor por defecto.
Aquí, `scoreWithBonus 5` es lo mismo que `scoreWithBonus 5 1`.

Los argumentos se siguen pasando en orden.
Por eso solo puedes omitir los argumentos con valor por defecto que estén al final de una llamada.

```lean
def boxVolume (length : Nat) (width : Nat := 10) (height : Nat := 10) : Nat :=
  length * width * height

#eval boxVolume 2     -- 200
#eval boxVolume 2 5   -- 100
#eval boxVolume 2 5 3 -- 30
```

## Argumentos con nombre

También puedes pasar un argumento indicando el nombre de su parámetro, escrito `(name := value)`.

```lean
#eval boxVolume 2 (height := 3) -- 60
```

Esta llamada mantiene el valor por defecto de `width`, pero establece `height`.
Solo con argumentos posicionales no habría forma de saltarse `width`.

Los argumentos con nombre se pueden dar en cualquier orden y se pueden mezclar con los posicionales.

```lean
#eval boxVolume (height := 3) (length := 2) -- 60
```

Los argumentos con nombre también hacen que una llamada sea más fácil de leer, porque indican qué significa cada valor.
