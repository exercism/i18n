# Dicas

## Geral

- Leia sobre [pipelines][pipelines] e [listas de comandos][lists] no manual do bash.
- Cada comando em um pipeline lê a saída do comando anterior a ele.
- Os comandos `grep`, `cut`, `sort`, `uniq`, `head` e `tail` fazem, cada um, uma tarefa pequena.
  Consulte as páginas de manual deles para encontrar as opções de que você precisa.
- Experimente cada pipeline um comando de cada vez.
  Só acrescente o próximo comando quando a saída até o momento estiver do jeito certo.

## 1. Liste as fontes dos erros

- Mantenha apenas as linhas que têm `ERROR` como nível.
- Use `cut` para selecionar um campo e informe qual caractere separa os campos.
- `sort` tem uma opção para remover linhas duplicadas.

## 2. Encontre o nível mais comum

- Comece selecionando o nível de cada entrada.
- `uniq` só compara linhas que estão lado a lado, então ordene as linhas primeiro.
- `uniq` pode imprimir a contagem das linhas que combina.
  Isso coloca a contagem na frente de cada linha, depois de alguns espaços.
- Ordene as linhas contadas outra vez, desta vez por número, para que a maior contagem venha primeiro.
- `head` pega linhas do início da sua entrada.
- Remova a contagem da saída.
  `tr` pode reduzir espaços repetidos a um só, e aí `cut` pode selecionar um campo.

## 3. Mostre os erros recentes

- Comece com o mesmo `grep` da primeira tarefa.
- `tail` pega linhas do final da sua entrada, e a opção dele recebe o número de linhas a pegar.
- Para imprimir a fonte e a mensagem, `cut` pode selecionar um intervalo de campos: um número seguido de um traço seleciona esse campo e todos os campos depois dele.

## 4. Dispare o alarme

- `grep` tem uma opção que faz com que ele não imprima nada.
  O status de saída dele pode ser usado para saber se encontrou algo.
- O operador `&&` roda o próximo comando só se o anterior tiver dado certo.
- O status de saída de uma lista de comandos é o status de saída do último comando que rodou.
  Se `grep` não encontrar nada, o status de saída dele não é zero.

## 5. Verifique o arquivo de log

- Use o mesmo `grep` silencioso da tarefa anterior, com uma opção que permite que um padrão corresponda a qualquer uma das duas palavras.
- O operador `||` roda o próximo comando só se o anterior tiver falhado.
- O comando `exit` encerra o script.
  Ele recebe um argumento opcional que define o status de saída, e, por padrão, usa o status de saída anterior.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
