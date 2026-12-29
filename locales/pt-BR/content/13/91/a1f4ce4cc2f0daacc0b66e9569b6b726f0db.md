# Complemento às instruções

## Especificidades do SNOBOL4

Seu código em `binary-search.sno` é executado uma vez para cada teste.
Antes de cada execução, o teste define estas variáveis:

- `INPUT.ARRAY`, a lista ordenada, uma string de inteiros separados por `;`, como `1;3;4;6;8;9;11`
- `INPUT.VALUE`, o valor a encontrar, um inteiro

Uma lista vazia é a string nula.

Coloque em `RESULT` a posição do valor na lista, como um número.
O primeiro item fica na posição 0.

Se a entrada for inválida, coloque esta mensagem de erro em `RESULT`:

- `value not in array`
