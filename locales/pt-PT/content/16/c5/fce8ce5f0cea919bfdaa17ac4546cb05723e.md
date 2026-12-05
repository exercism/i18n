# Executar os testes

Para executares os testes, executa este comando dentro do diretório do exercício:

```bash
$ julia runtests.jl
```

Para executares os testes com vários threads (necessário para o exercício Frequência de Letras em Paralelo, opcional nos restantes exercícios), executa:

```bash
julia -t auto runtests.jl
```

A forma `auto` usa todos os núcleos do teu computador.
