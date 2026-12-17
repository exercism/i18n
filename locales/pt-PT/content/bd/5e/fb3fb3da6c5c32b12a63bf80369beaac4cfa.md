# Instruções

Tens uma vontade repentina de comer panquecas.
Como pessoa moderna e inclinada para a técnica, decides escrever um script bash que imprime a tua lista de compras.

A lista de compras completa está guardada num ficheiro.
Passa o nome do ficheiro ao script como primeiro argumento da linha de comandos.
O código inicial guarda esse argumento na variável `shopping_list_file` por ti; as variáveis serão abordadas mais tarde.
Cada tarefa acrescenta algo ao mesmo script, por isso preserva a saída das tarefas anteriores.
Não imprimas nada além da saída pedida.

Executa o script com:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Imprime o nome da lista de compras

Usa `head`, `awk` ou `sed` (ou outra ferramenta com que estejas à vontade) para imprimir apenas a primeira linha de `"$shopping_list_file"`.
Lê o nome a partir do ficheiro em vez de imprimires um nome fixo com `echo`.
Não precisas de aprender estas ferramentas em profundidade para este exercício; as dicas fornecem comandos adequados.

Com o ficheiro fornecido, a saída deve ser:

```text
Ingredients for pancakes
```

## 2. Conta os ingredientes

Antes de saíres, ficas curioso por saber quantos artigos tem esta lista de compras.
Não precisas de uma contagem exata dos ingredientes: o número total de linhas do ficheiro é uma aproximação suficientemente boa.

Usa `wc` para contar as linhas em `"$shopping_list_file"`.
Imprime uma linha em branco depois do nome da lista de compras e antes desta contagem.

Com o ficheiro fornecido, esta tarefa acrescenta a seguinte saída depois dessa linha em branco:

```text
21 shopping-list.txt
```

## 3. Imprime a substituição do buttermilk

Chegas à loja e descobres que já não há buttermilk.
Felizmente, a secção das substituições diz que podes usar leite normal.

Depois da contagem de linhas, imprime uma linha em branco.
De seguida, usa `echo` para imprimir a seguinte frase:

```text
The substitution for buttermilk is    regular milk
```

Os quatro espaços entre `is` e `regular milk` são intencionais.
A tua saída tem de coincidir exatamente com isto.
