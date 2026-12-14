# Οδηγίες

Σε αυτή την άσκηση, υλοποιείς έναν πίνακα υψηλών σκορ για ένα παιχνίδι arcade χρησιμοποιώντας πίνακες key-value της MoonScript.

## 1. Δημιούργησε έναν νέο πίνακα υψηλών σκορ

Όρισε τη `create_score_board` που δεν παίρνει ορίσματα και επιστρέφει έναν νέο πίνακα με μία μόνο εγγραφή που αντιστοιχεί το `"The Best Ever"` στο `1000000`.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. Πρόσθεσε παίκτες σε έναν πίνακα υψηλών σκορ

Όρισε τη `add_player(score_board, player, score)` που ορίζει το `player` σε `score` μέσα στο `score_board` και επιστρέφει το `score_board`.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. Αφαίρεσε παίκτες από έναν πίνακα σκορ

Όρισε τη `remove_player(score_board, player)` που αφαιρεί το `player` από το `score_board` και επιστρέφει το `score_board`.
Αν ο `player` δεν βρίσκεται στον πίνακα, άφησε το `score_board` όπως είναι.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. Αύξησε το σκορ ενός παίκτη

Όρισε τη `update_score(score_board, player, points)` που προσθέτει τους `points` στο τρέχον σκορ του `player` (με προεπιλογή το `0` αν ο `player` δεν βρίσκεται ακόμη στον πίνακα) και επιστρέφει το `score_board`.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. Έλεγξε αν ένας πίνακας σκορ είναι κενός

Όρισε τη `is_board_empty(score_board)` που επιστρέφει `true` αν το `score_board` δεν έχει εγγραφές, και `false` διαφορετικά.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. Δημιούργησε μια καταγραφή παίκτη

Όρισε τη `make_player_record(player, score)` που επιστρέφει έναν πίνακα με κλειδιά `player` και `score` ορισμένα στα ορίσματα που δίνονται.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
