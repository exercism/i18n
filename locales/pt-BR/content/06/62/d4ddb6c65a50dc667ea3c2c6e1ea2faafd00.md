# Dicas

## Geral

- Não existe `new` em uma classe imutável.
  O `create` começa com uma variável do tipo `SAME`, que já existe, assim como o `create` da introdução.
- A rotina de atributo que recebe um valor não altera a variável na qual é chamada.
  Ela retorna um novo rumo, e é por isso que esse rumo é o valor retornado.

## 1. Obter um rumo

- O `%` coloca um número dentro do intervalo, mas `-10 % 360` dá `350` só porque o `%` do Sather nunca dá negativo quando o lado direito é positivo.
  Então um `%` já basta por si só, sem caso especial para negativos.
- A pós-condição fica entre o tipo de retorno e o `is`, e `result` é o rumo que está sendo retornado.
  Dá para ler os graus dele como em qualquer atributo.

## 2. Girar

- Some o giro aos degrees e crie um novo rumo a partir do total com `#`.
- O `create` já traz a resposta de volta para dentro do intervalo, então não há nada a fazer quando o giro passa de north.

## 3. Comparar

- Uma linha só: compare os dois `degrees`.
- O tipo do argumento é `SAME`, e você lê o atributo dele do jeito de sempre, com um ponto.

## 4. Nomear o ponto

- O truque é deslocar meio segmento antes de dividir pelo tamanho de um segmento, para que o que se mede seja o *centro* de cada ponto.
  Depois, aplicar `%` com o número de pontos traz o topo do intervalo de volta para north, deixando 0 para north, 1 para north-east, e assim por diante.
- Depois, um `case` sobre esse número, com os oito nomes, e também um `else`, que o `case` sempre precisa, mesmo quando os oito ramos cobrem todos os valores possíveis.

## 5. Escrever o resultado

- O `+` junta as partes, mas só uma string pode ter coisas somadas a ela.
  Aqui o número vem primeiro, então ele precisa de `.str` para começar a junção.
  `"a" + 1` funciona; `1 + "a"` não compila.
- Chame `point` em vez de calcular o nome de novo.
