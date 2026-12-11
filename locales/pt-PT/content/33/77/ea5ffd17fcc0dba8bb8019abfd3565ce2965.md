# Instruções

Abriu um novo clube de poesia na cidade e estás a pensar aparecer por lá.
Como já houve incidentes no passado, o clube tem uma política de entrada muito específica que tens de dominar antes de tentares entrar.

O clube de poesia tem duas portas, uma à frente e outra atrás, e ambas estão vigiadas.
Para entrares, tens de descobrir a palavra-passe do dia.

A palavra-passe baseia-se sempre num poema e pode ser obtida num processo com dois passos:

1. O guarda recita o poema, uma linha de cada vez, e tu tens de responder com a letra adequada dessa linha.
2. De seguida, o guarda diz-te de uma só vez todas as letras com que respondeste, e tu tens de as escrever num papel, num formato específico.

Os detalhes do processo dependem da porta por onde estás a tentar entrar.

## 1. Obtém a primeira letra de uma frase

Para determinares as letras da palavra-passe da porta da frente, tens de responder com a primeira letra de cada linha do poema que o guarda te recita.

Para conseguirem uma palavra-passe bonita, os membros do clube de poesia gostam de usar poemas **acrósticos**.
Isto significa que a primeira letra de cada frase forma uma palavra.
Aqui está um exemplo de um dos seus escritores preferidos, Michael Lockwood:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando o guarda recita `Stands so high`, respondes com `S`.
Quando o guarda recita `Huge hooves too`, respondes com `H`.

Define o procedimento `frontDoorResponse`, que recebe uma linha do poema como argumento e devolve o primeiro caráter dessa linha.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. Põe a primeira letra em maiúscula

Agora que já tens todas as letras corretas, para obteres a palavra-passe da porta da frente só precisas de escrever a palavra com a capitalização certa.

Define o procedimento `frontDoorPassword`, que recebe uma string (as letras que reuniste na tarefa 1) e a devolve com a capitalização correta: o primeiro caráter em maiúscula e todos os restantes em minúscula.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. Obtém a última letra de uma frase

Para determinares as letras da palavra-passe da porta de trás, tens de responder com a última letra de cada linha do poema que o guarda te recita.

Os membros do clube de poesia são mesmo espertos.
O poema mencionado antes também é **teléstico**, o que significa que a última letra de cada frase também forma uma palavra:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

Quando o guarda recita `Stands so high`, respondes com `h`.
Quando o guarda recita `Huge hooves too`, respondes com `o`.

Repara que, por vezes, o guarda faz pausas estilísticas (sob a forma de espaços em branco) no início ou no fim de uma linha.
Tens de ignorar essas pausas para obteres a letra correta.

Define o procedimento `backDoorResponse`, que recebe uma linha do poema como argumento e devolve o último caráter dessa linha que não seja um espaço em branco.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. Sê educado

Para entrares no clube de poesia pela porta de trás, tens de ser muito educado.
Por isso, para obteres a palavra-passe, desta vez tens de escrever a palavra com a capitalização correta e acrescentar `", please"` no fim.

Define o procedimento `backDoorPassword`, que recebe uma string (as letras que reuniste na tarefa 3) e devolve a versão educada da palavra-passe com a capitalização correta.

```tcl
backDoorPassword "horse"
# => Horse, please
```
