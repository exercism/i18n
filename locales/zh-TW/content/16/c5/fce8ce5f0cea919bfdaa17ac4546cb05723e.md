# 執行測試

要執行測試，請在練習目錄中執行這個指令：

```bash
$ julia runtests.jl
```

若要以多執行緒執行（「平行字母頻率」練習必須這麼做，其他練習則可選），請執行：

```bash
julia -t auto runtests.jl
```

`auto`形式會使用你電腦上的所有核心。
