# Вказівки

У цій вправі ми створюємо табло рекордів для аркадної гри, використовуючи таблиці ключ-значення MoonScript.

## 1. Створіть нове табло рекордів

Визначте `create_score_board`, яка не приймає аргументів і повертає нову таблицю з одним записом, що зіставляє `"The Best Ever"` зі значенням `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Додайте гравців до табло рекордів

Визначте `add_player(score_board, player, score)`, яка встановлює для `player` значення `score` у `score_board` і повертає `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Видаліть гравців із табло рекордів

Визначте `remove_player(score_board, player)`, яка видаляє `player` з `score_board` і повертає `score_board`.
Якщо `player` немає на табло, залиште `score_board` без змін.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Збільште рахунок гравця

Визначте `update_score(score_board, player, points)`, яка додає `points` до поточного рахунку `player` (типове значення `0`, якщо `player` ще немає на табло) і повертає `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Перевірте, чи табло рекордів порожнє

Визначте `is_board_empty(score_board)`, яка повертає `true`, якщо `score_board` не має записів, і `false` в іншому разі.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Створіть запис гравця

Визначте `make_player_record(player, score)`, яка повертає таблицю з ключами `player` і `score`, встановленими в передані аргументи.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
