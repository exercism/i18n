# 说明

镇上新开了一家诗歌俱乐部，你正打算去参加。由于以前出过一些状况，俱乐部有一套非常具体的门禁规矩，你得先弄明白才能尝试进门。

诗歌俱乐部有两扇门，一扇前门，一扇后门，两扇门都有人把守。想进门，你需要算出当天的口令。

口令总是以一首诗为依据，可以通过两步推出来：

1. 守卫会一行一行地朗诵这首诗，你要针对每一行给出对应的字母。
2. 守卫随后会把你回答过的所有字母一次性告诉你，你需要按特定格式把它们写在一张纸上。

具体怎么做，取决于你想进的是哪扇门。

## 1. 获取句子的首字母

要确定前门口令的字母，你需要针对守卫朗诵的每一行诗，回答这一行的首字母。

为了得到漂亮的口令，俱乐部成员喜欢用**藏头诗**。也就是说，每句话的首字母会拼成一个单词。下面这首出自他们最喜欢的作家之一 Michael Lockwood：

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

当守卫念到 `Stands so high` 时，你要回答 `S`。当守卫念到 `Huge hooves too` 时，你要回答 `H`。

定义一个 `frontDoorResponse` 过程，它接受一行诗作为实参，返回这一行的第一个字符。

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. 将单词首字母大写

现在你已经拿到了所有正确的字母，要得到前门口令，你只需要把这个单词的大小写写对。

定义一个 `frontDoorPassword` 过程，它接受一个字符串（也就是你在任务 1 中得到的字母组合），并以正确的大小写形式返回：第一个字符大写，其余字符全部小写。

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. 获取句子的最后一个字母

要确定后门口令的字母，你需要针对守卫朗诵的每一行诗，回答这一行的最后一个字母。

俱乐部成员真的很聪明。前面提到的那首诗同时也是**藏尾诗**，也就是说，每句话的最后一个字母也能拼成一个单词：

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

当守卫念到 `Stands so high` 时，你要回答 `h`。当守卫念到 `Huge hooves too` 时，你要回答 `o`。

注意，守卫有时会在行首或行尾做风格上的停顿（以空白字符的形式）。你需要忽略这些停顿，才能得出正确的字母。

定义一个 `backDoorResponse` 过程，它接受一行诗作为实参，返回这一行中最后一个非空白字符。

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. 要有礼貌

要从后门进入诗歌俱乐部，你需要格外有礼貌。所以这次推口令时，你要把单词的大小写写对，并在末尾加上 `", please"`。

定义一个 `backDoorPassword` 过程，它接受一个字符串（也就是你在任务 3 中得到的字母组合），返回首字母大写并加上了礼貌后缀的版本。

```tcl
backDoorPassword "horse"
# => Horse, please
```
