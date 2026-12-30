# 說明

Elyse 準備好要和她的朋友們玩撲克牌遊戲了。
她需要幾個輔助操作，用來格式化手牌、從牌堆發出一段牌、預覽獎勵牌、抽牌到自己的手牌，以及將字串拆分成一手牌。

你有六個任務，每個操作各一個。
除了指定的輸出之外，不要印出任何東西。

這個程式使用_子命令介面_。
第一個引數指明要執行的操作，其餘的引數則是該操作自己的輸入。
`card_games.sh`裡的起始程式碼已經幫你處理好`case`的分派與引數擷取。

## 1. 將手牌格式化為分隔的字串

給定一個分隔字串和一個牌的陣列，把所有牌印在同一行，並以分隔字串的第一個字元連接起來。
如果手牌是空的，就印出一個空行。

```bash
bash card_games.sh format_hand "," 2 5 7 9
```

```text
2,5,7,9
```

## 2. 從牌堆發出一段牌

給定起始的`offset`（從 0 開始計數）、`count`，以及牌堆中的牌的陣列，從`offset`開始印出`count`張牌，在同一行以空格分隔。
如果剩下的牌少於`count`張，就印出所有剩下的牌。
如果`count`為`0`，就印出一個空行。

```bash
bash card_games.sh deal_cards 1 3 2 4 6 8 10
```

```text
4 6 8
```

## 3. 取出牌堆剩下的牌

給定起始的`offset`（從 0 開始計數）和牌堆中的牌的陣列，印出從`offset`到牌堆結尾的所有牌，在同一行以空格分隔。
如果`offset`超出牌堆結尾，就印出一個空行。

```bash
bash card_games.sh rest_of_deck 2 2 4 6 8 10
```

```text
6 8 10
```

## 4. 預覽獎勵牌但不修改手牌

給定一張`bonus`牌和`hand`中的牌的陣列，完成`preview_with_bonus`函式，讓它以傳值的方式接收獎勵牌和`hand`的元素，把獎勵牌附加到它的區域副本，然後在同一行印出預覽的手牌，並以空格分隔。
接著回到`preview_bonus`分支，用同樣的方式在第二行印出原本的`hand`，確認它沒有被修改（如果`hand`是空的，第二行就是空的）。

```bash
bash card_games.sh preview_bonus 11 2 4 6
```

```text
2 4 6 11
2 4 6
```

## 5. 原地抽一張牌到手牌

給定一張`new_card`和`hand`中的牌的陣列，完成`draw_in_place`函式。
`draw_in_place`會接收`hand`陣列的**名稱**和`new_card`。
它使用 nameref 把`new_card`附加到呼叫方的陣列。
然後讓`draw_card`分支在同一行印出更新後的`hand`，並以空格分隔。

```bash
bash card_games.sh draw_card 11 2 4 6
```

```text
2 4 6 11
```

## 6. 將字串拆分成一手牌

Elyse 的朋友把一手牌寫成單一字串傳過來。
給定一個分隔字元和該字串，將字串拆分成`hand`陣列，然後把每張牌印在各自的行上。
如果字串是空的，就印出一個空行。

```bash
bash card_games.sh split_hand "," "Ace of Spades,7,Queen of Clubs"
```

```text
Ace of Spades
7
Queen of Clubs
```
