# Instruções

Você teve uma vontade repentina de comer panquecas.
Como uma pessoa moderna e inclinada à tecnologia, você decide escrever um script bash que imprima sua lista de compras.

A lista de compras completa está armazenada em um arquivo.
Passe o nome do arquivo para o script como seu primeiro argumento de linha de comando.
O código inicial armazena esse argumento na variável `shopping_list_file` para você; as variáveis serão abordadas mais adiante.
Cada tarefa acrescenta algo ao mesmo script, então preserve a saída das tarefas anteriores.
Não imprima nada além da saída solicitada.

Rode o script com:

```bash
bash shopping.sh shopping-list.txt
```

## 1. Imprima o nome da lista de compras

Use `head`, `awk` ou `sed` (ou qualquer outra ferramenta que você conheça) para imprimir apenas a primeira linha de `"$shopping_list_file"`.
Leia o nome do arquivo em vez de imprimir um nome fixo no código com `echo`.
Você não precisa aprender essas ferramentas a fundo para este exercício; as dicas fornecem comandos adequados.

Com o arquivo fornecido, a saída deve ser:

```text
Ingredients for pancakes
```

## 2. Conte os ingredientes

Antes de sair, bate a curiosidade: quantos itens há nesta lista de compras?
Você não precisa de uma contagem exata de ingredientes: o número total de linhas no arquivo é uma aproximação boa o suficiente.

Use `wc` para contar as linhas de `"$shopping_list_file"`.
Imprima uma linha em branco depois do nome da lista de compras e antes dessa contagem.

Com o arquivo fornecido, esta tarefa acrescenta a seguinte saída depois dessa linha em branco:

```text
21 shopping-list.txt
```

## 3. Imprima a substituição do leitelho

Você chega à loja e descobre que o leitelho acabou.
Felizmente, a seção de substituições diz que você pode usar leite comum.

Depois da contagem de linhas, imprima uma linha em branco.
Em seguida, use `echo` para imprimir a seguinte frase:

```text
The substitution for buttermilk is    regular milk
```

Os quatro espaços entre `is` e `regular milk` são intencionais.
Sua saída deve corresponder exatamente a isso.
