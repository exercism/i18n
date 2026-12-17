# 説明

エレナは新聞工場の新しい品質管理責任者です。
会社に来たばかりのエレナは、工場のプロセスを見直して改善できるところがないか探すことにしました。
調べてみると、技術者たちは多くの品質チェックを手作業で行っていました。
自動化のよい機会になると考えた彼女は、フリーランスのエンジニアに、機械を監視するソフトウェアを書いてほしいと依頼してきました。

## 1. 部屋の湿度をチェックする

最初の任務は、生産室の湿度を監視することです。
部屋の湿度は、センサーがすでにパーセンテージで報告してくれます。

湿度のパーセンテージを受け取る`humidity-check`手続きを定義しましょう。

- 湿度が70を超えていたら、`error`でエラーを発生させます。
  whoには`'humidity-check`を、唯一のirritantには湿度を指定します。
  メッセージは自由に決めてかまいません。
- そうでなければ、`#t`を返します。

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. 過熱をチェックする

エレナは最初の仕事にとても満足し、次は機械の温度を監視してほしいと頼んできました。
技術者のグレッグと話しているうちに、機械の温度が500°Cを超えると、技術者たちは過熱を心配し始めることがわかりました。

それぞれの機械には、内部の温度を測るセンサーが付いています。
センサーはとても繊細でよく壊れ、そうなると技術者が交換する必要があります。
壊れたセンサーは、温度の代わりに`#f`を報告します。

あとでこの2つの問題には別々に対応する必要があるので、それぞれ違う種類の例外を発生させる必要があります。

温度を受け取る`temperature-check`手続きを定義しましょう。

- センサーが壊れていたら、`assertion-violation`でアサーション違反を発生させ、whoには`'temperature-check`を指定します。
- 温度が500を超えていたら、`error`でエラーを発生させます。
  whoには`'temperature-check`を、唯一のirritantには温度を指定します。
- そうでなければ、`#t`を返します。

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. 機械のエラーを定義する

機械に問題が起きたときは、そのすべてを報告する1つの例外がほしいところです。

2つのフィールドを持つ`machine-error`レコード型を定義しましょう。

- `humidity-problem`: 湿度の問題を表すシンボルで、問題がなければ`#f`。
- `temperature-problem`: 温度の問題を表すシンボルで、問題がなければ`#f`。

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. 機械を監視する

では、これらのチェックを組み合わせましょう。
湿度と温度を受け取り、両方のチェックを実行する`machine-monitor`手続きを定義します。

- `humidity-check`がエラーを発生させたら湿度の問題は`'humidity-too-high`、そうでなければ`#f`です。
- `temperature-check`がアサーション違反を発生させたら温度の問題は`'sensor-broken`、エラーを発生させたら`'overheating`、そうでなければ`#f`です。
- 何か問題があれば、両方の問題を保持する`machine-error`レコードを発生させます。
- すべて問題なければ、`#t`を返します。

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
