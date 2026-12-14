# निर्देश

इस अभ्यास में आप MoonScript की की-वैल्यू टेबल का उपयोग करके एक आर्केड गेम के लिए हाई स्कोर बोर्ड बना रहे हैं।

## 1. नया हाई स्कोर बोर्ड बनाइए

`create_score_board` नाम का फंक्शन बनाइए जो कोई आर्गुमेंट नहीं लेता और एक नई टेबल लौटाता है जिसमें सिर्फ एक एंट्री होती है और `"The Best Ever"` की वैल्यू `1000000` होती है।

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. हाई स्कोर बोर्ड में खिलाड़ी जोड़िए

`add_player(score_board, player, score)` नाम का फंक्शन बनाइए जो `score_board` में `player` की वैल्यू `score` कर देता है और `score_board` लौटाता है।

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. स्कोर बोर्ड से खिलाड़ी हटाइए

`remove_player(score_board, player)` नाम का फंक्शन बनाइए जो `score_board` से `player` को हटा देता है और `score_board` लौटाता है।
अगर `player` बोर्ड पर नहीं है, तो `score_board` को जैसा है वैसा ही रहने दीजिए।

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. किसी खिलाड़ी का स्कोर बढ़ाइए

`update_score(score_board, player, points)` नाम का फंक्शन बनाइए जो `player` के मौजूदा स्कोर में `points` जोड़ता है (अगर `player` अभी बोर्ड पर नहीं है तो स्कोर `0` मान लेता है) और `score_board` लौटाता है।

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. जाँचिए कि स्कोर बोर्ड खाली है या नहीं

`is_board_empty(score_board)` नाम का फंक्शन बनाइए जो `true` लौटाता है अगर `score_board` में कोई एंट्री नहीं है, वरना `false` लौटाता है।

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. खिलाड़ी का रिकॉर्ड बनाइए

`make_player_record(player, score)` नाम का फंक्शन बनाइए जो एक टेबल लौटाता है जिसमें `player` और `score` कीज़ की वैल्यू दिए गए आर्गुमेंट के बराबर होती हैं।

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
