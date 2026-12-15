# Iteradores

Percorrer um array com um contador exige quatro linhas de preparação antes de acontecer trabalho algum:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

O contador, o teste de fim e o incremento não têm nada a ver com semear sementes. Um **iterador** trata das três coisas.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` entrega um elemento em cada volta e termina o ciclo quando já não há mais. Sem contador e nenhuma forma de passar do fim do array.

## Pede primeiro ao iterador

Quando um iterador fica sem valores, o ciclo termina ali mesmo, a meio da linha que o chamou. Tudo o que essa linha já tinha feito fica feito. O Sather trabalha cada linha da esquerda para a direita, por isso em

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

o `"Sow "` já foi impresso quando `elt!` não encontra mais nada, e a saída acaba com um `Sow ` a mais. Guarda o valor numa variável, numa linha só para ele, como acima, e só depois o usa. Quando essa linha termina o ciclo, ainda nada aconteceu.

## O ponto de exclamação

O `!` assinala um iterador. Já viste três: `until!`, `while!` e `break!`. Seguem todos a mesma regra: **um iterador só pode ser chamado dentro de um ciclo.** Escrever `crops.elt!` fora de um ciclo é um erro.

Quando um iterador é chamado dentro de um ciclo, é-lhe pedido um valor em cada volta. Quando já não tem nenhum, o ciclo termina imediatamente, onde quer que a chamada esteja no corpo.

## Quatro para começar

`elt!` dá os elementos de um array ou de uma string, por ordem.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Os elementos de uma string são os seus carateres, por isso numa string `elt!` dá um `CHAR` em cada volta:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` conta. `1.upto!(3)` dá 1, 2, 3 e depois termina o ciclo.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Quando só interessa quantas voltas são dadas, `times!` é mais simples. `3.times!` corre o ciclo três vezes e não dá nada de todo, logo não há variável a nomear. É uma instrução por si só:

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` termina o ciclo de imediato, por isso o corpo não chega a executar-se.

Contar de `0` até `.size - 1` dá as posições de um array, para quando a posição também interessa, além do valor:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` conta ao contrário. `3.downto!(1)` dá 3, 2, 1. Contar de `.size - 1` até `0` visita as posições de trás para a frente, o que é a forma rápida de encontrar o *último* de algo: para no primeiro que encontrares a andar para trás.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Os parênteses fazem a diferença. Sem eles, `crops.size - 1.downto!(0)` conta de `1` para baixo, não da última posição, porque a chamada acontece antes da subtração.

`stepto!` conta em passos de qualquer tamanho. `1.stepto!(9, 2)` dá 1, 3, 5, 7, 9: de `1` a `9`, de dois em dois. Para antes de passar do fim, por isso `1.stepto!(10, 4)` dá 1, 5, 9. Um passo negativo conta para trás: `10.stepto!(0, -5)` dá 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

As quatro são rotinas normais que por acaso terminam em `!`, por isso são todas chamadas com um ponto, num array ou num número.

## Guardar a resposta

O ciclo termina sozinho, por isso tudo o que for calculado dentro dele tem de ser guardado numa variável declarada **fora**. Caso contrário, desaparece quando o ciclo termina.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Dividir uma string

`(s + c).split!(c)` dá as partes da string `s` separadas pelo caráter `c`, com cada parte a terminar em `c`:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Tira o último caráter de cada parte para obteres as palavras isoladas:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
