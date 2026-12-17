# Instruções

Uma organização de pesquisa percebeu que alguns de seus pesquisadores juniores vêm usando métodos menos que ideais em suas análises.
Um desses métodos é converter probabilidades em números de ponto flutuante imediatamente, antes de fazer outros cálculos.

Os pesquisadores seniores preferem usar frações exatas nos cálculos, que nunca perdem precisão.
Eles gostariam de saber se os hábitos dos pesquisadores juniores mudaram os resultados de seus estudos.

Havia dois tipos de estudo:

- Muitos testes foram realizados, cada um dando uma probabilidade de sucesso, e então a média dessas probabilidades foi calculada.
- Muitos eventos independentes foram testados, e a probabilidade de todos eles ocorrerem foi calculada multiplicando suas probabilidades entre si.

Os pesquisadores seniores pedem que você escreva procedimentos que mostrem se o uso de números de ponto flutuante causou erros de arredondamento e que deem o resultado exato quando causou.

## 1. Dê a razão entre sucessos e tentativas

Defina o procedimento `success-ratios`, que recebe duas listas de mesmo comprimento, `successes` e `trials`.
Em cada posição, `successes` contém o número de sucessos para o total de tentativas indicado em `trials`.

Retorne uma lista com as frações exatas de sucessos em relação às tentativas, na mesma ordem.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Encontre as probabilidades como números de ponto flutuante

Defina o procedimento `probabilities`, que recebe as mesmas duas listas.
Retorna as mesmas razões da tarefa 1, mas como números de ponto flutuante, como fariam os pesquisadores juniores.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Verifique a média das probabilidades

Defina o procedimento `check-mean`, que recebe as mesmas duas listas.

Encontre a média das razões exatas da tarefa 1 e a média dos números de ponto flutuante da tarefa 2.
Para cada uma, some os números e depois divida pela quantidade de números.

Depois, converta a média exata para um número de ponto flutuante e compare-a com a média dos números de ponto flutuante.

- Se forem iguais, retorne `#t`.
- Se forem diferentes, retorne a média exata.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Verifique a probabilidade de eventos independentes

Defina o procedimento `check-probability`, que recebe as mesmas duas listas.

Multiplique entre si as razões exatas da tarefa 1 e, separadamente, os números de ponto flutuante da tarefa 2.
Depois, converta o produto exato para um número de ponto flutuante e compare-o com o produto dos números de ponto flutuante.

- Se forem iguais, retorne `#t`.
- Se forem diferentes, retorne o produto exato.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Recupere uma fração simples

Alguns relatórios antigos fornecem apenas uma probabilidade como número de ponto flutuante, como `0.333`, arredondada a partir de uma fração que os pesquisadores não têm mais.
Os pesquisadores seniores gostariam de recuperar uma fração provável.

Defina o procedimento `simplest-ratio`, que recebe um número de ponto flutuante `probability` e uma `tolerance` exata.
Retorna a fração exata mais simples, a que tem o menor denominador, que está a uma distância de no máximo `tolerance` de `probability`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
