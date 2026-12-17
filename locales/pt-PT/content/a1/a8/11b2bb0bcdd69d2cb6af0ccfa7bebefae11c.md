# Dicas

## Geral

- Lê sobre [pipelines][pipelines] e [listas de comandos][lists] no manual do bash.
- Cada comando num pipeline lê a saída do comando anterior.
- Os comandos `grep`, `cut`, `sort`, `uniq`, `head` e `tail` fazem cada um uma tarefa pequena.
  Lê as respetivas páginas de manual para encontrares as opções de que precisas.
- Experimenta cada pipeline um comando de cada vez.
  Acrescenta o comando seguinte só quando a saída até aí estiver certa.

## 1. Lista as fontes dos erros

- Mantém apenas as linhas que têm `ERROR` como nível.
- Usa o `cut` para selecionar um campo e diz-lhe qual é o caráter que separa os campos.
- O `sort` tem uma opção para remover linhas duplicadas.

## 2. Encontra o nível mais comum

- Começa por selecionar o nível de cada entrada.
- O `uniq` só compara linhas que estão uma ao lado da outra, por isso ordena as linhas primeiro.
- O `uniq` pode imprimir a contagem das linhas que combina.
  Isso coloca a contagem à frente de cada linha, depois de alguns espaços.
- Ordena outra vez as linhas contadas, desta vez por número, para que a maior contagem fique em primeiro lugar.
- O `head` tira linhas do início da sua entrada.
- Remove a contagem da saída.
  O `tr` pode comprimir espaços repetidos num só, e depois o `cut` pode selecionar um campo.

## 3. Mostra os erros recentes

- Começa com o mesmo `grep` da primeira tarefa.
- O `tail` tira linhas do fim da sua entrada, e a sua opção recebe o número de linhas a tirar.
- Para imprimir a fonte e a mensagem, o `cut` pode selecionar um intervalo de campos: um número seguido de um hífen seleciona esse campo e todos os campos depois dele.

## 4. Dá o alarme

- O `grep` tem uma opção que faz com que não imprima nada.
  O seu estado de saída pode ser usado para saber se encontrou alguma coisa.
- O operador `&&` executa o comando seguinte só se o anterior tiver corrido bem.
- O estado de saída de uma lista de comandos é o estado de saída do último comando que correu.
  Se o `grep` não encontrar nada, o seu estado de saída não é zero.

## 5. Verifica o ficheiro de registo

- Usa o mesmo `grep` silencioso da tarefa anterior, com uma opção que permite que um padrão corresponda a qualquer das duas palavras.
- O operador `||` executa o comando seguinte só se o anterior tiver falhado.
- O comando `exit` termina o script.
  Recebe um argumento opcional que define o seu estado de saída, e por omissão usa o estado de saída anterior.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
