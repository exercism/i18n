# 說明

鎮上最近開了一間新的詩社，你正考慮要不要去參加。
因為以前發生過一些事，所以這間詩社的入場規則非常特別，你得先學會這些規則，才能嘗試進場。

詩社有兩扇門，一扇前門、一扇後門，兩扇都有警衛看守。
想進去，你得先想出當天的密碼。

密碼總是根據一首詩而來，可以分成兩個步驟推導出來：

1. 警衛會一行一行地唸出這首詩，你要用該行中對應的字母回應。
2. 接著，警衛會一口氣說出你剛才回應的所有字母，而你需要依照特定格式把它們寫在一張紙上。

這個流程的細節取決於你想進的是哪一扇門。

## 1. 取得句子的第一個字母

要找出前門密碼的字母，你需要用警衛唸給你的每一行詩的第一個字母來回應。

為了讓密碼好看一點，詩社的成員喜歡用**藏頭詩**。
也就是說，每句的第一個字母會拼成一個字。
以下是他們最喜愛的作家之一 Michael Lockwood 的作品：

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

當警衛唸到 `Stands so high` 時，你要回應 `S`。
當警衛唸到 `Huge hooves too` 時，你要回應 `H`。

定義 `frontDoorResponse` 程序，它接受一行詩作為引數，並回傳該行的第一個字元。

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. 將單字改成首字母大寫

現在你已經拿到所有正確的字母了，接下來只要把這個字正確地改成首字母大寫，就能得到前門的密碼。

定義 `frontDoorPassword` 程序，它接受一個字串（你在任務 1 找到的字母組合），並回傳正確的大寫形式：第一個字元大寫，其餘字元全部小寫。

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. 取得句子的最後一個字母

要找出後門密碼的字母，你需要用警衛唸給你的每一行詩的最後一個字母來回應。

詩社的成員真的很聰明。
前面提到的那首詩同時也是**藏尾詩**，意思是每句的最後一個字母也會拼成一個字：

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

當警衛唸到 `Stands so high` 時，你要回應 `h`。
當警衛唸到 `Huge hooves too` 時，你要回應 `o`。

要注意的是，警衛有時會在一行的開頭或結尾做點風格上的停頓（也就是空白）。
你得忽略這些停頓，才能得出正確的字母。

定義 `backDoorResponse` 程序，它接受一行詩作為引數，並回傳該行最後一個非空白字元。

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. 有禮貌一點

想從後門進入詩社，你得格外有禮貌。
所以這次要推導出密碼，你需要把這個字正確地改成首字母大寫，並在結尾加上 `", please"`。

定義 `backDoorPassword` 程序，它接受一個字串（你在任務 3 找到的字母組合），並回傳加上禮貌用語的大寫密碼。

```tcl
backDoorPassword "horse"
# => Horse, please
```
