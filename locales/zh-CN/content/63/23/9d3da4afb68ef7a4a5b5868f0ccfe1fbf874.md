# 说明

Elyse 准备和朋友们玩几局卡牌游戏了。
她需要几个辅助操作：把一手牌格式化成字符串、从牌堆里发出一段牌、预览奖励牌、把牌抽进手里，以及把字符串拆分成一手牌。

一共有六个任务，每个操作对应一个。
除了要求输出的内容，不要打印任何其他东西。

这个程序使用_子命令接口_。
第一个参数指明要执行的操作，其余参数则是该操作自己的输入。
`card_games.sh` 里的起始代码已经帮你处理好了 `case` 分发和参数提取。

## 1. 将手牌格式化为用分隔符连接的字符串

给定一个分隔符字符串和一个由牌组成的数组，把所有牌打印在同一行上，用分隔符的第一个字符连接。
如果手牌为空，打印一个空行。

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. 从牌堆中发出一段牌

给定起始的 `offset`（从 0 开始计数）、`count`，以及一个由牌堆中的牌组成的数组，从 `offset` 开始打印 `count` 张牌，写在同一行内，用空格分隔。
如果剩下的牌不足 `count` 张，就打印所有剩余的牌。
如果 `count` 为 `0`，打印一个空行。

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. 取走牌堆剩下的牌

给定起始的 `offset`（从 0 开始计数）和一个由牌堆中的牌组成的数组，打印从 `offset` 到牌堆末尾的所有牌，写在同一行内，用空格分隔。
如果 `offset` 已经超出牌堆末尾，打印一个空行。

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. 预览奖励牌而不修改手牌

给定一张 `bonus` 牌和一个由 `hand` 中的牌组成的数组，补全 `preview_with_bonus` 函数，让它按值接收奖励牌以及 `hand` 的各个元素，把奖励牌追加到自己的本地副本上，并在同一行内打印预览后的手牌，用空格分隔。
然后回到 `preview_bonus` 分支，用同样的方式在第二行打印原来的 `hand`，以确认它没有被修改（如果 `hand` 原本为空，第二行就是空行）。

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. 原地把一张牌抽进手牌

给定一张 `new_card` 和一个由 `hand` 中的牌组成的数组，补全 `draw_in_place` 函数。
`draw_in_place` 接收 `hand` 数组的**名称**和 `new_card`。
它借助 nameref 把 `new_card` 追加到调用方的数组里。
然后让 `draw_card` 分支在同一行内打印更新后的 `hand`，用空格分隔。

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. 将字符串拆分成一手牌

Elyse 的朋友把一手牌作为一个字符串发过来。
给定一个分隔符字符和这个字符串，把字符串拆分成 `hand` 数组，然后每张牌单独打印一行。
如果字符串为空，打印一个空行。

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
