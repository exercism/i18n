# دستورالعمل‌ها

در این تمرین، شما با استفاده از جدول‌های کلید-مقدار MoonScript یک تخته امتیازات برای یک بازی آرکید پیاده‌سازی می‌کنید.

## 1. ساخت یک تخته امتیازات تازه

تابع `create_score_board` را تعریف کنید که هیچ آرگومانی نمی‌گیرد و جدول تازه‌ای برمی‌گرداند که تنها یک ورودی دارد و `"The Best Ever"` را به `1000000` نگاشت می‌کند.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. افزودن بازیکن به تخته امتیازات

تابع `add_player(score_board, player, score)` را تعریف کنید که `player` را در `score_board` برابر با `score` قرار می‌دهد و `score_board` را برمی‌گرداند.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. حذف بازیکن از تخته امتیازات

تابع `remove_player(score_board, player)` را تعریف کنید که `player` را از `score_board` حذف می‌کند و `score_board` را برمی‌گرداند.
اگر `player` روی تخته نباشد، `score_board` بدون تغییر می‌ماند.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. افزایش امتیاز یک بازیکن

تابع `update_score(score_board, player, points)` را تعریف کنید که `points` را به امتیاز فعلی `player` اضافه می‌کند (اگر `player` هنوز روی تخته نباشد، مقدار پیش‌فرض `0` است) و `score_board` را برمی‌گرداند.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. بررسی خالی بودن تخته امتیازات

تابع `is_board_empty(score_board)` را تعریف کنید که اگر `score_board` هیچ ورودی‌ای نداشته باشد `true` را برمی‌گرداند و در غیر این صورت `false` را.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. ساخت یک رکورد بازیکن

تابع `make_player_record(player, score)` را تعریف کنید که جدولی برمی‌گرداند که کلیدهای `player` و `score` آن برابر با آرگومان‌های داده‌شده هستند.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
