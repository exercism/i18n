# 테스트 실행하기

테스트를 실행하려면 연습 문제 디렉터리에서 다음 명령어를 실행해요:

```bash
$ julia runtests.jl
```

여러 스레드에서 실행하려면 (Parallel Letter Frequency 연습 문제에서는 필요하고, 다른 연습 문제에서는 선택 사항이에요) 다음 명령어를 실행해요:

```bash
julia -t auto runtests.jl
```

`auto`를 지정하면 컴퓨터의 모든 코어를 사용해요.
