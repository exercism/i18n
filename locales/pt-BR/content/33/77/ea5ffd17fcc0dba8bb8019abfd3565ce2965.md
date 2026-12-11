# Instruções

Um novo clube de poesia abriu na cidade, e você está pensando em ir.
Como já houve incidentes no passado, o clube tem uma política de entrada bem específica que você precisa dominar antes de tentar entrar.

O clube de poesia tem duas portas, uma da frente e uma dos fundos, e as duas têm guardas.
Para entrar, você vai precisar descobrir a senha do dia.

A senha é sempre baseada em um poema e pode ser obtida em um processo de duas etapas:

1. O guarda recita o poema, uma linha por vez, e você precisa responder com a letra adequada daquela linha.
2. Em seguida, o guarda diz de uma vez todas as letras que você respondeu, e você precisa anotá-las em um pedaço de papel em um formato específico.

Os detalhes do processo dependem da porta pela qual você está tentando entrar.

## 1. Obter a primeira letra de uma frase

Para descobrir as letras da senha da porta da frente, você precisa responder com a primeira letra de cada linha do poema que o guarda recita para você.

Para chegar a uma senha bonita, os membros do clube de poesia gostam de usar poemas **acrósticos**.
Isso significa que a primeira letra de cada frase forma uma palavra.
Veja um exemplo de um dos escritores favoritos deles, Michael Lockwood:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando o guarda recitar `Stands so high`, você vai responder com `S`.
Quando o guarda recitar `Huge hooves too`, você vai responder com `H`.

Defina o procedimento `frontDoorResponse`, que recebe uma linha do poema como argumento e retorna o primeiro caractere dessa linha.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Capitalizar uma palavra

Agora que você tem todas as letras corretas, tudo o que precisa fazer para obter a senha da porta da frente é capitalizar a palavra corretamente.

Defina o procedimento `frontDoorPassword`, que aceita uma string (as letras combinadas que você encontrou na tarefa 1) e a retorna capitalizada corretamente: o primeiro caractere em maiúscula e todos os demais em minúscula.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Obter a última letra de uma frase

Para descobrir as letras da senha da porta dos fundos, você precisa responder com a última letra de cada linha do poema que o guarda recita para você.

Os membros do clube de poesia são bem espertos.
O poema mencionado antes também é **teléstico**, o que significa que a última letra de cada frase também forma uma palavra:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando o guarda recitar `Stands so high`, você vai responder com `h`.
Quando o guarda recitar `Huge hooves too`, você vai responder com `o`.

Repare que, às vezes, o guarda faz pausas estilísticas (na forma de espaços em branco) no começo ou no fim de uma linha.
Você vai precisar ignorar essas pausas para obter a letra correta.

Defina o procedimento `backDoorResponse`, que recebe uma linha do poema como argumento e retorna o último caractere dessa linha que não seja espaço em branco.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Seja educado

Para entrar no clube de poesia pela porta dos fundos, é preciso uma dose extra de educação.
Então, para obter a senha, desta vez você precisa capitalizar a palavra corretamente e adicionar `", please"` no final.

Defina o procedimento `backDoorPassword`, que aceita uma string (as letras combinadas que você encontrou na tarefa 3) e retorna a versão educada da senha capitalizada.

```tcl
backDoorPassword "horse"
# => Horse, please
```
