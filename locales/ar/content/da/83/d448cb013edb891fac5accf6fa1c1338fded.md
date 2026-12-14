# التعليمات

في هذا التمرين، ستُنفّذ لوحة نتائج عالية للعبة أركيد باستخدام جداول المفتاح والقيمة في MoonScript.

## 1. أنشئ لوحة نتائج عالية جديدة

عرّف الدالة `create_score_board` التي لا تأخذ أي وسائط وتُرجع جدولًا جديدًا فيه مدخل واحد يربط `"The Best Ever"` بالقيمة `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. أضف لاعبين إلى لوحة النتائج العالية

عرّف الدالة `add_player(score_board, player, score)` التي تضبط `player` على `score` في `score_board` وتُرجع `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. أزل اللاعبين من لوحة النتائج

عرّف الدالة `remove_player(score_board, player)` التي تزيل `player` من `score_board` وتُرجع `score_board`.
إذا لم يكن `player` على اللوحة، فاترك `score_board` دون تغيير.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. زد نتيجة لاعب

عرّف الدالة `update_score(score_board, player, points)` التي تضيف `points` إلى نتيجة `player` الحالية (وتفترض `0` إذا لم يكن `player` على اللوحة بعد) وتُرجع `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. تحقّق مما إذا كانت لوحة النتائج فارغة

عرّف الدالة `is_board_empty(score_board)` التي تُرجع `true` إذا لم يكن في `score_board` أي مدخلات، وتُرجع `false` خلاف ذلك.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. أنشئ سجل لاعب

عرّف الدالة `make_player_record(player, score)` التي تُرجع جدولًا فيه مفتاحا `player` و`score` مضبوطان على الوسيطين المعطيين.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
