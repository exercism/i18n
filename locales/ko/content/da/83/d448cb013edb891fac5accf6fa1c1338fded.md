# 지시문

이 연습 문제에서는 MoonScript의 키-값 테이블을 사용해 아케이드 게임의 최고 점수 보드를 구현해요.

## 1. 새로운 최고 점수 보드 만들기

`create_score_board`를 인자 없이 정의해서, `"The Best Ever"`를 `1000000`에 대응시키는 항목 하나만 담은 새 테이블을 반환하게 해요.

```moonscript
high_score_board.create_score_board!
-- => {["The Best Ever"]: 1000000}
```

## 2. 최고 점수 보드에 플레이어 추가하기

`add_player(score_board, player, score)`를 정의해서, `score_board`에서 `player`의 점수를 `score`로 설정하고 `score_board`를 반환하게 해요.

```moonscript
board = high_score_board.create_score_board!
high_score_board.add_player board, "Dave Thomas", 0
-- => {["The Best Ever"]: 1000000, ["Dave Thomas"]: 0}
```

## 3. 점수 보드에서 플레이어 제거하기

`remove_player(score_board, player)`를 정의해서, `score_board`에서 `player`를 제거하고 `score_board`를 반환하게 해요.
`player`가 보드에 없다면 `score_board`를 그대로 둬요.

```moonscript
high_score_board.remove_player {Alice: 100, Bob: 200}, "Alice"
-- => {Bob: 200}
```

## 4. 플레이어 점수 올리기

`update_score(score_board, player, points)`를 정의해서, `player`의 현재 점수에 `points`를 더하고(`player`가 아직 보드에 없다면 현재 점수를 `0`으로 간주해요) `score_board`를 반환하게 해요.

```moonscript
high_score_board.update_score {["Jose Valim"]: 486373}, "Jose Valim", 12000
-- => {["Jose Valim"]: 498373}
```

## 5. 점수 보드가 비어 있는지 확인하기

`is_board_empty(score_board)`를 정의해서, `score_board`에 항목이 하나도 없으면 `true`를, 그렇지 않으면 `false`를 반환하게 해요.

```moonscript
high_score_board.is_board_empty {}
-- => true

high_score_board.is_board_empty {Alice: 100}
-- => false
```

## 6. 플레이어 레코드 만들기

`make_player_record(player, score)`를 정의해서, `player`와 `score` 키가 주어진 인자로 설정된 테이블을 반환하게 해요.

```moonscript
high_score_board.make_player_record "Ada", 250
-- => {player: "Ada", score: 250}
```
