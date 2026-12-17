# Instruções

A Elena é a nova gestora de qualidade de uma fábrica de jornais.
Como acabou de chegar à empresa, decidiu rever alguns dos processos da fábrica para ver o que pode ser melhorado.
Descobriu que os técnicos fazem muitas verificações de qualidade à mão.
Vê uma boa oportunidade para automatização e pede-te, como programador independente, que escrevas software para monitorizar as máquinas.

## 1. Verifica o nível de humidade da sala

A tua primeira missão é monitorizar o nível de humidade da sala de produção.
Um sensor já indica a humidade da sala, em percentagem.

Define o procedimento `humidity-check`, que recebe a percentagem de humidade.

- Se a humidade estiver acima de 70, lança um erro com `error`.
  O seu who deve ser `'humidity-check`, e o seu único irritante deve ser a humidade.
  A mensagem fica ao teu critério.
- Caso contrário, devolve `#t`.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Verifica se há sobreaquecimento

A Elena ficou muito satisfeita com a tua primeira tarefa e pede-te para monitorizares a temperatura das máquinas.
Enquanto conversas com um técnico, o Greg, ficas a saber que, se a temperatura de uma máquina ultrapassar 500°C, os técnicos começam a preocupar-se com o sobreaquecimento.

Cada máquina tem um sensor que mede a sua temperatura interna.
O sensor é muito sensível e avaria com frequência. Depois, os técnicos têm de o substituir.
Um sensor avariado indica `#f` em vez de uma temperatura.

Mais tarde, vais precisar de reagir de forma diferente aos dois problemas. Por isso, têm de lançar tipos diferentes de exceção.

Define o procedimento `temperature-check`, que recebe a temperatura.

- Se o sensor estiver avariado, lança uma violação de asserção com `assertion-violation`, com `'temperature-check` como who.
- Se a temperatura estiver acima de 500, lança um erro com `error`.
  O seu who deve ser `'temperature-check`, e o seu único irritante deve ser a temperatura.
- Caso contrário, devolve `#t`.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Define um erro de máquina

Quando uma máquina tem problemas, queres uma única exceção que indique todos eles.

Define o tipo de registo `machine-error`, com dois campos:

- `humidity-problem`: um símbolo que nomeia o problema de humidade, ou `#f` se não houver nenhum;
- `temperature-problem`: um símbolo que nomeia o problema de temperatura, ou `#f` se não houver nenhum.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Monitoriza a máquina

Agora reúne as verificações.
Define o procedimento `machine-monitor`, que recebe a humidade e a temperatura e executa ambas as verificações.

- O problema de humidade é `'humidity-too-high` se `humidity-check` tiver lançado um erro, e `#f` caso contrário.
- O problema de temperatura é `'sensor-broken` se `temperature-check` tiver lançado uma violação de asserção, `'overheating` se tiver lançado um erro, e `#f` caso contrário.
- Se houver algum problema, lança um registo `machine-error` que contenha ambos os problemas.
- Se estiver tudo bem, devolve `#t`.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
