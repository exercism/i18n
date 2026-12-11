# ヒント

## 全般

- クラスは`oo::class create RemoteControlCar { ... }`で定義します。
- オブジェクトはそれぞれ独自の名前空間を持つので、`constructor`や`method`の本体の中で`variable`を使うと、車ごとの状態を分けたまま保てます。
- 詳しくは、[Tclのoo::classマニュアル][class-man]、[Tclのmyマニュアル][my-man]、[Tclのselfマニュアル][self-man]を参照してください。

## 1. 新しいラジコンカーを作る

- `RemoteControlCar`クラスの本体の中で`constructor {} { ... }`を宣言します。これは`new`や`create`で車を作ったときに自動的に実行されます。
- `variable`は初期値を省略できます（`variable name value`）。そのため、コンストラクターの中でインスタンス変数の宣言と初期化を1つのコマンドでまとめて書けます。

## 2. 走った距離を表示する

- メソッドは、コンストラクターで宣言したインスタンス変数を自動的に参照できるわけではありません。`distanceDisplay`の中で`variable`を使い、`distance`をメソッドのスコープにリンクしてください。
- リンクできたら、あとは説明文にある表示用の文字列に埋め込むだけです。

## 3. バッテリー残量をパーセントで表示する

- `distance`のときと同じように、`variable`で`battery`を`batteryDisplay`にリンクします。
- まずバッテリーが空の場合を条件分岐で処理し、それ以外のときは残りのパーセントを整形します（`${battery}`のような波括弧を使うと、変数名と後ろに続く`%`をはっきり分けられます）。

## 4. 車を走らせる

- `method drive {}`の中で、`variable`を使って`battery`と`distance`の両方をリンクします。
- 更新には`if {$battery > 0}`で条件を付け、`incr`で`distance`と`battery`を更新します。

## 5. ステータスとオブジェクトの同一性を報告する

- メソッドの中で`my`を使うと、現在のオブジェクトの別のメソッドを呼び出せます。そこで`status`は`distanceDisplay`と`batteryDisplay`を再利用し、その結果を組み合わせられます。
- 引数なしで呼び出すと、`self`は現在のオブジェクトのコマンド名を返すので、`carName`はそれをそのまま返せます。

[class-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/class.html
[my-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/my.html
[self-man]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/self.html
