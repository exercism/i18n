# ヒント

## 全般

- `for`と`while`の条件式は、必ず波括弧で囲みます（`for {set i 0} {$i < $len} {incr i}`や`while {$days < $len}`）。また、条件の中の部分式を`[expr {...}]`で囲まないでください。
- リストの要素を順番にすべて調べるときは`foreach`を、特定のインデックスの範囲や独自の増分を扱うときは`for`を使うのがおすすめです。
- Tclのループコマンドは`""`を返すので、ループの前に合計用の変数を初期化し、ループの後にそれを返します。
- [ループの概念][loops]、[リストの概念][lists]、そしてTcl 9.0の公式マニュアル（[`foreach`][tcl-foreach]、[`for`][tcl-for]、[`while`][tcl-while]、[`break`][tcl-break]、[`continue`][tcl-continue]）も参照してください。

## 1. 訪れる鳥の合計数を計算する

- `$birdsPerDay`の各日の数値を反復処理するには、`foreach`を使います（最初の引数には`$`を付けずに変数名を渡します）。
- 各日の数値は`incr`で合計に足し込んでいきます。

## 2. 特定の週に訪れる鳥の数を計算する

- `$week`の開始インデックスは`expr {($week - 1) * 7}`で計算し、終了インデックスはそこから`7`日後（その位置は含まない）とします。
- 開始インデックスから終了インデックスまで`for`ループを使い、各要素には`lindex`でアクセスします。

## 3. 数え間違いを修正する

- `incr`には増分の引数を渡せること（`incr i 2`）を覚えておきましょう。これは`for`ループの`next`スクリプトに直接書くこともできます。
- 現在の要素を`lindex`で読み取り、`1`を足して、インデックス`$i`にあるローカル変数`birdsPerDay`を`lset`で更新します。

## 4. 目標の鳥の数に達するまでにかかった日数を求める

- `$target <= 0`の場合は、最初に`0`を返して処理します。
- `$birdsPerDay`にまだ日が残っていて、かつ累計がまだ`$target`未満である間、続く`while`ループを使います（`$total >= $target`になったら`break`で早めに抜けてもかまいません）。
- ループが終わったら、`$total`が`$target`に達したかどうかを確認し、日数を返すか`-1`を返すかを決めます。

## 5. カメラが止まる前の忙しい日の鳥の数を合計する

- `$birdsPerDay`を`foreach`で反復処理し、各日の数値を調べます。
- 数値が`-1`なら、`break`でループをすぐに抜けます。
- 数値が`5`未満なら、忙しい日の合計に足す前に`continue`でその回の残りの処理を飛ばします。

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
