# Instruções

Elena é a nova gerente de qualidade de uma fábrica de jornais.
Como acabou de chegar à empresa, decidiu revisar alguns dos processos da fábrica para ver o que pode ser melhorado.
Ela descobriu que os técnicos fazem muitas verificações de qualidade manualmente.
Ela vê uma boa oportunidade de automação e pede para você, desenvolvedor freelancer, escrever um software para monitorar as máquinas.

## 1. Verifique o nível de umidade da sala

Sua primeira missão é monitorar o nível de umidade da sala de produção.
Um sensor já informa a umidade da sala, em porcentagem.

Defina o procedimento `humidity-check`, que recebe a porcentagem de umidade.

- Se a umidade estiver acima de 70, lance um erro com `error`.
  O parâmetro who deve ser `'humidity-check`, e o único irritante deve ser a umidade.
  A mensagem fica a seu critério.
- Caso contrário, retorne `#t`.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. Verifique se há superaquecimento

Elena ficou muito satisfeita com sua primeira tarefa e pede para você monitorar a temperatura das máquinas.
Enquanto conversa com um técnico, Greg, você fica sabendo que, se a temperatura de uma máquina ultrapassar 500°C, os técnicos começam a se preocupar com superaquecimento.

Cada máquina tem um sensor que mede sua temperatura interna.
O sensor é muito sensível e costuma quebrar, e aí os técnicos precisam trocá-lo.
Um sensor quebrado informa `#f` em vez de uma temperatura.

Mais adiante você vai precisar reagir de forma diferente aos dois problemas, então eles precisam lançar tipos diferentes de exceção.

Defina o procedimento `temperature-check`, que recebe a temperatura.

- Se o sensor estiver quebrado, lance uma violação de asserção com `assertion-violation`, com `'temperature-check` como who.
- Se a temperatura estiver acima de 500, lance um erro com `error`.
  O parâmetro who deve ser `'temperature-check`, e o único irritante deve ser a temperatura.
- Caso contrário, retorne `#t`.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. Defina um erro de máquina

Quando uma máquina tem problemas, você quer uma única exceção que informe todos eles.

Defina o tipo de registro `machine-error`, com dois campos:

- `humidity-problem`: um símbolo que nomeia o problema de umidade, ou `#f` se não houver nenhum;
- `temperature-problem`: um símbolo que nomeia o problema de temperatura, ou `#f` se não houver nenhum.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. Monitore a máquina

Agora junte as verificações.
Defina o procedimento `machine-monitor`, que recebe a umidade e a temperatura e executa as duas verificações.

- O problema de umidade é `'humidity-too-high` se `humidity-check` tiver lançado um erro, e `#f` caso contrário.
- O problema de temperatura é `'sensor-broken` se `temperature-check` tiver lançado uma violação de asserção, `'overheating` se tiver lançado um erro, e `#f` caso contrário.
- Se houver algum problema, lance um registro `machine-error` contendo os dois.
- Se estiver tudo bem, retorne `#t`.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
