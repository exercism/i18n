# Instruções

Uma organização de investigação reparou que alguns dos seus investigadores juniores têm vindo a utilizar métodos menos do que ideais nas suas análises.
Um desses métodos consiste em converter probabilidades em números de vírgula flutuante logo à partida, antes de fazer mais cálculos.

Os investigadores seniores preferem usar frações exatas nos cálculos, que nunca perdem precisão.
Gostariam de saber se os hábitos dos investigadores juniores alteraram os resultados dos seus estudos.

Havia dois tipos de estudo:

- Foram realizados muitos testes, cada um dos quais dava uma probabilidade de sucesso, e depois calculou-se a média dessas probabilidades.
- Foram testados muitos acontecimentos independentes e calculou-se a probabilidade de todos ocorrerem, multiplicando as respetivas probabilidades.

Os investigadores seniores pedem-te para escreveres procedimentos que mostrem se a utilização de números de vírgula flutuante causou erros de arredondamento e que devolvam o resultado exato quando isso aconteceu.

## 1. Indica a razão entre sucessos e tentativas

Define o procedimento `success-ratios`, que recebe duas listas do mesmo comprimento, `successes` e `trials`.
Em cada posição, `successes` indica o número de sucessos face ao número de tentativas indicado em `trials`.

Devolve uma lista com as frações exatas correspondentes à razão entre sucessos e tentativas, na mesma ordem.

```scheme
(success-ratios '(1 2 3) '(4 5 6))  ; => (1/4 2/5 1/2)
```

## 2. Obtém as probabilidades como números de vírgula flutuante

Define o procedimento `probabilities`, que recebe as mesmas duas listas.
Devolve as mesmas razões da tarefa 1, mas como números de vírgula flutuante, tal como os investigadores juniores fariam.

```scheme
(probabilities '(1 2 3) '(4 5 6))  ; => (0.25 0.4 0.5)
```

## 3. Verifica a média das probabilidades

Define o procedimento `check-mean`, que recebe as mesmas duas listas.

Determina a média das razões exatas da tarefa 1 e a média dos números de vírgula flutuante da tarefa 2.
Para cada uma, soma os números e depois divide pelo número de elementos.

Depois converte a média exata num número de vírgula flutuante e compara-a com a média dos números de vírgula flutuante.

- Se forem iguais, devolve `#t`.
- Se diferirem, devolve a média exata.

```scheme
(check-mean '(9 4 7 8 6) '(22 22 11 17 12))  ; => #t
(check-mean '(6 5 9 8 9) '(21 19 13 25 22))  ; => 1873629/4754750
```

## 4. Verifica a probabilidade de acontecimentos independentes

Define o procedimento `check-probability`, que recebe as mesmas duas listas.

Multiplica entre si as razões exatas da tarefa 1 e, separadamente, os números de vírgula flutuante da tarefa 2.
Depois converte o produto exato num número de vírgula flutuante e compara-o com o produto dos números de vírgula flutuante.

- Se forem iguais, devolve `#t`.
- Se diferirem, devolve o produto exato.

```scheme
(check-probability '(2 9 4 4 5) '(15 11 17 19 15))  ; => #t
(check-probability '(9 8 5 4 3) '(22 14 19 25 18))  ; => 12/7315
```

## 5. Recupera uma fração simples

Alguns relatórios antigos indicam apenas uma probabilidade como número de vírgula flutuante, como `0.333`, arredondada a partir de uma fração que os investigadores já não têm.
Os investigadores seniores gostariam de recuperar uma fração provável.

Define o procedimento `simplest-ratio`, que recebe um número de vírgula flutuante `probability` e uma tolerância exata `tolerance`.
Devolve a fração exata mais simples, a que tem o menor denominador, cuja diferença em relação a `probability` não excede `tolerance`.

```scheme
(simplest-ratio 0.333 1/100)  ; => 1/3
(simplest-ratio 0.1 1/20)     ; => 1/7
```
