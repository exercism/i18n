# 說明

你負責學校話劇的道具表。
道具是一份對應表，把道具的名稱對應到它的數量。

在布幕升起之前，演員們會來問某樣道具能不能拿走。
你查看表並告訴他們；你還不會把任何東西交出去。
這些任務都不會更動對應表。

這三個任務都寫在`MISSING_PROPS`類別裡。

## 1. 我們有多少個？

回傳某種道具的數量。
如果這種道具根本不在表上，就拋出字串 `"Unknown prop: "`，後面接上它的名稱。

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

注意「有零個」和「根本沒這種東西」之間的差別。
列為零的道具是已知的，只是用完了。

## 2. 可以拿走一個嗎？

回傳如果拿走一個，還會剩多少個。
不要更動對應表：這只是在確認。
如果這種道具列在表上，但已經一個都不剩，就拋出 `"Out of "`，後面接上它的名稱。

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

如果道具根本不在表上，仍然應該拋出 `"Unknown prop: ..."`，而且你不應該把這則訊息寫兩次。

## 3. 回報

無論發生什麼事，都改成回傳一則訊息，而不是拋出。
這是回覆給那位演員的答案，而且和任務 2 一樣，不會更動對應表。

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

當可以拿走一個時，訊息是 `"Took "`、名稱、`", "`、還會剩多少個，再加上 `" left"`。
如果不能拿走，訊息就正好是原本會拋出的內容。
