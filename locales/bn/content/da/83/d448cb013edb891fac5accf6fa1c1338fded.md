# নির্দেশনা

এই অনুশীলনীতে আপনি MoonScript-এর কী (key)-ভ্যালু টেবিল ব্যবহার করে একটি আর্কেড গেমের জন্য হাই স্কোর বোর্ড তৈরি করছেন।

## 1. একটি নতুন হাই স্কোর বোর্ড তৈরি করুন

কোনো আর্গুমেন্ট না নিয়ে `create_score_board` ডিফাইন করুন, যা `"The Best Ever"`-কে `1000000`-এ ম্যাপ করা একটি মাত্র এন্ট্রিসহ নতুন একটি টেবিল রিটার্ন করে।

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. হাই স্কোর বোর্ডে প্লেয়ার যোগ করুন

`add_player(score_board, player, score)` ডিফাইন করুন, যা `score_board`-এ `player`-এর মান `score` সেট করে এবং `score_board` রিটার্ন করে।

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. স্কোর বোর্ড থেকে প্লেয়ার সরান

`remove_player(score_board, player)` ডিফাইন করুন, যা `score_board` থেকে `player` সরিয়ে দেয় এবং `score_board` রিটার্ন করে।
বোর্ডে `player` না থাকলে `score_board` অপরিবর্তিত রাখুন।

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. প্লেয়ারের স্কোর বাড়ান

`update_score(score_board, player, points)` ডিফাইন করুন, যা `player`-এর বর্তমান স্কোরের সাথে `points` যোগ করে (`player` এখনো বোর্ডে না থাকলে ডিফল্ট হিসেবে `0` ধরে নেয়) এবং `score_board` রিটার্ন করে।

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. স্কোর বোর্ড খালি কি না যাচাই করুন

`is_board_empty(score_board)` ডিফাইন করুন, যা `score_board`-এ কোনো এন্ট্রি না থাকলে `true` এবং অন্যথায় `false` রিটার্ন করে।

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. প্লেয়ার রেকর্ড তৈরি করুন

`make_player_record(player, score)` ডিফাইন করুন, যা প্রদত্ত আর্গুমেন্টের মানে সেট করা `player` ও `score` কী (key) সহ একটি টেবিল রিটার্ন করে।

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
