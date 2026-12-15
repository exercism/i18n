# Instruções

Estás a tomar conta da mesa dos adereços da peça de teatro da escola. Os adereços são um mapa que liga o nome de cada adereço à quantidade que existe.

Antes de o pano subir, o elenco vem perguntar se pode levar um adereço. Verificas a mesa e dizes-lhes; ainda não entregas nada. Nenhuma destas tarefas altera o mapa.

As três tarefas ficam todas na classe `MISSING_PROPS`.

## 1. Quantos temos?

Devolve quantos há de um adereço. Se o adereço não estiver de todo na mesa, lança a string `"Unknown prop: "` seguida do nome dele.

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

Repara na diferença entre teres zero de um adereço e esse adereço não existir. Um adereço listado com zero é conhecido; simplesmente acabou.

## 2. Pode levar-se um?

Devolve quantos sobrariam se um fosse levado. Não alteres o mapa: isto é apenas uma verificação. Se o adereço estiver listado mas não houver nenhum, lança `"Out of "` seguido do nome dele.

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

Um adereço que não esteja de todo na mesa deve continuar a lançar `"Unknown prop: ..."`, e não deves ter de escrever essa mensagem duas vezes.

## 3. Faz o relatório

Devolve uma mensagem em vez de lançar uma exceção, aconteça o que acontecer. Esta é a resposta que se lê ao membro do elenco e, tal como na tarefa 2, deixa o mapa intacto.

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

Quando é possível levar um, a mensagem é `"Took "`, o nome, `", "`, quantos sobrariam e `" left"`. Quando não é possível, a mensagem é exatamente o que foi lançado.
