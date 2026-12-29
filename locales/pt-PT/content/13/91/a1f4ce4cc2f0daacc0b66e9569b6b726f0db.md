# Apêndice às instruções

## Especificidades do SNOBOL4

O teu código em `binary-search.sno` é executado uma vez por cada teste.
Antes de cada execução, o teste define estas variáveis:

- `INPUT.ARRAY`, a lista ordenada, uma string de inteiros separados por `;`, como `1;3;4;6;8;9;11`
- `INPUT.VALUE`, o valor a encontrar, um inteiro

Uma lista vazia é a string nula.

Coloca em `RESULT` a posição do valor na lista, como número.
O primeiro item fica na posição 0.

Se o valor de entrada for inválido, coloca antes esta mensagem de erro em `RESULT`:

- `value not in array`
