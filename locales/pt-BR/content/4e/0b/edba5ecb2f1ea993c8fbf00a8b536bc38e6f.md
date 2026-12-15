# Iteradores

Percorrer um array com um contador exige quatro linhas de controle antes de qualquer trabalho de verdade acontecer:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

O contador, o teste de parada e o passo não têm nada a ver com plantar sementes. Um **iterador** faz as três coisas.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` entrega um elemento a cada volta e encerra o laço quando não há mais nenhum. Sem contador e sem chance de passar do fim do array.

## Pergunte ao iterador primeiro

Quando um iterador fica sem elementos, o laço termina ali mesmo, no meio da linha que o chamou. Tudo o que aquela linha já tinha feito permanece feito. O Sather percorre uma linha da esquerda para a direita, então em

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "` já foi impresso quando `elt!` não encontra mais nada, e a saída termina com um `Sow ` sobrando. Guarde o valor em uma variável, em uma linha própria, como acima, e depois use esse valor. Quando essa linha encerra o laço, ainda não aconteceu nada.

## O ponto de exclamação

O `!` marca um iterador. Você já viu três deles, `until!`, `while!` e `break!`, e todos seguem a mesma regra: **um iterador só pode ser chamado dentro de um laço.** Escrever `crops.elt!` fora de um laço é um erro.

Um iterador chamado dentro de um laço é solicitado a fornecer um valor a cada volta. Quando ele não tem mais nenhum, o laço termina imediatamente, onde quer que a chamada esteja no corpo.

## Quatro para começar

`elt!` fornece os elementos de um array ou de uma string, em ordem.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Os elementos de uma string são seus caracteres, então em uma string `elt!` fornece um `CHAR` a cada volta:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` conta. `1.upto!(3)` fornece 1, 2, 3 e depois encerra o laço.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Quando só importa o número de voltas, `times!` é mais simples. `3.times!` roda o laço três vezes e não fornece nada mesmo, então não há variável para nomear: é uma instrução por si só:

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` encerra o laço na hora, então o corpo não roda nenhuma vez.

Contar de `0` até `.size - 1` dá as posições de um array, para quando a posição importa tanto quanto o valor:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` conta no sentido contrário. `3.downto!(1)` fornece 3, 2, 1. Contar de `.size - 1` até `0` visita as posições de trás para frente, o que é um jeito rápido de encontrar o *último* de algo: pare no primeiro que aparecer indo para trás.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Os parênteses fazem diferença. Sem eles, `crops.size - 1.downto!(0)` conta para trás a partir de `1`, não da última posição, porque a chamada acontece antes da subtração.

`stepto!` conta em passos de qualquer tamanho. `1.stepto!(9, 2)` fornece 1, 3, 5, 7, 9: de `1` a `9`, de dois em dois. Para antes de passar do fim, então `1.stepto!(10, 4)` fornece 1, 5, 9. Um passo negativo conta para trás: `10.stepto!(0, -5)` fornece 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

As quatro são rotinas comuns que por acaso terminam em `!`, então todas são chamadas com um ponto, em um array ou em um número.

## Guardando a resposta

O laço termina sozinho, então tudo o que for calculado dentro dele precisa ser guardado em uma variável declarada **fora**; caso contrário, desaparece quando o laço termina.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Dividindo uma string

`(s + c).split!(c)` fornece as partes da string `s` separadas pelo caractere `c`, com cada parte terminando em `c`:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Descarte o último caractere de cada parte para obter as palavras isoladas:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
