# 运行测试

要运行测试，请在练习目录中执行以下命令：

```bash
$ julia runtests.jl
```

要在多线程上运行（“Parallel Letter Frequency”练习需要，其他练习可选），请执行：

```bash
julia -t auto runtests.jl
```

`auto`形式会使用你电脑上的全部核心。
