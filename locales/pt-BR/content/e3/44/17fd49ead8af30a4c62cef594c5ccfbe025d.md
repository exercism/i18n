# Instructions

Você está cuidando da mesa de adereços da peça da escola.
Os adereços são um mapa que vai do nome de um adereço para quantos existem dele.

Antes de a cortina subir, o elenco vem perguntar se dá para pegar um adereço.
Você confere a mesa e responde; ainda não entrega nada.
Nenhuma dessas tarefas altera o mapa.

As três tarefas ficam na classe `MISSING_PROPS`.

## 1. Quantos nós temos?

Retorne quantos existem de um adereço.
Se o adereço não estiver na mesa de jeito nenhum, lance a string `"Unknown prop: "` seguida do nome dele.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Repare na diferença entre ter zero de algo e não existir tal coisa.
Um adereço listado com zero é conhecido; ele simplesmente acabou.

## 2. Dá para pegar um?

Retorne quantos sobrariam se um fosse tirado.
Não altere o mapa: isto é só uma verificação.
Se o adereço estiver listado, mas não houver nenhum, lance `"Out of "` seguido do nome dele.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Um adereço que não está na mesa de jeito nenhum ainda deve lançar `"Unknown prop: ..."`, e você não deve precisar escrever essa mensagem duas vezes.

## 3. Reporte

Retorne uma mensagem em vez de lançar, aconteça o que acontecer.
É essa resposta que você lê de volta para a pessoa do elenco e, assim como na tarefa 2, não altera o mapa.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Quando dá para pegar um, a mensagem é `"Took "`, o nome, `", "`, quantos sobrariam e `" left"`.
Quando não dá, a mensagem é exatamente o que foi lançado.
