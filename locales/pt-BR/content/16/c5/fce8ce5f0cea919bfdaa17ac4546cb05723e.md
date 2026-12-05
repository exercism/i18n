# Como rodar os testes

Para rodar os testes, execute este comando de dentro do diretório do exercício:

```bash
$ julia runtests.jl
```

Para rodar em várias threads (necessário no exercício Frequência de Letras em Paralelo e opcional nos demais exercícios), execute:

```bash
julia -t auto runtests.jl
```

A forma `auto` usa todos os núcleos do seu computador.
