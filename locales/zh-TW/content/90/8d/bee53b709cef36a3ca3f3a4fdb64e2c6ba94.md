# 提示

## 一般

- 每個程序都會回傳一個程序，所以它的主體是一個 `lambda`。
- `lambda` 可以使用外層程序的參數，這正是它成為閉包的原因。
- 轉換會以清單的形式回傳新的座標，所以要用 `car` 取出第一個，並用 `cdr` 的 `car` 取出第二個。
  [清單概念][concept-lists]的 `about.md` 介紹了 `cadr`，這是這個做法的快捷寫法。
- [R6RS 中關於程序的章節][ref-r6rs-lambda]說明了 `lambda`。

## 1. 轉換座標

- `lambda` 接收點的座標，而距離則來自 `translate2d` 自己的參數。

## 2. 縮放座標

- 這一題的結構和任務 1 相同，只是計算方式不同。

## 3. 合併兩個轉換

- `f` 和 `g` 都是程序，所以 `lambda` 可以呼叫它們。
- `g` 接收兩個數字，但 `f` 回傳的是裝有兩個數字的清單。
- 可以用 `let` 為 `f` 的結果命名，這麼一來就能從中取出座標。

## 4. 讓圖形留在畫布內

- `let*` 可以先為 `f` 的結果命名，再為它的每個座標命名。
- 像 `<=` 這類的比較可以接收兩個以上的引數，讓範圍檢查寫起來很短。
- 兩個座標都必須在畫布內，所以用 `and` 把兩個檢查合起來。

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists
