# 説明

イーロンはラジコンカーのコレクションを持っています。これから、その車をコードでモデル化していきましょう。
どの車も満充電の状態からスタートし、ボタンを押すたびに決まった距離だけ走り、走るたびに少しずつ電力を消費します。

モジュールが返すのは、`RemoteControlCar`という1つのクラスです。

## 1. 車を組み立てる

`RemoteControlCar`クラスを定義します。
コンストラクターは車の名前を受け取ります。
新しい車は、次のような値を持ちます。

- `name`: コンストラクターに渡された名前。
- `battery`: `100`。残っている電力の割合です。
- `distance`: `0`。走った距離（メートル）です。

```moonscript
car = RemoteControlCar "Zippy"
car.name      -- "Zippy"
car.battery   -- 100
car.distance  -- 0
```

## 2. 車を走らせる

`drive`メソッドを追加します。
呼び出すたびに、車は`20`メートル進み、バッテリーを`1`%消費します。

残っている電力が1回の走行で使う量より少ない場合、車は動かず、バッテリーも変化しません。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\drive!
car.distance  -- 40
car.battery   -- 98
```

## 3. 表示を読み取る

`display_distance`メソッドを追加します。このメソッドは`Driven <distance> metres`を返します。

`display_battery`メソッドを追加します。このメソッドは`Battery at <battery>%`を返し、バッテリーが`0`のときは`Battery empty`を返します。

```moonscript
car = RemoteControlCar "Zippy"
car\drive!
car\display_distance!  -- "Driven 20 metres"
car\display_battery!   -- "Battery at 99%"
```

## 4. 車をカスタマイズする

コンストラクターが省略可能な2番目の引数を受け取れるようにします。その引数は、`speed`と`drain`というキーを持つテーブルです。

- `speed`は、車が1回走るごとに進む距離（メートル）です。
  `speed`フィールドに保存します。
  デフォルトは`20`です。
- `drain`は、1回の走行で消費するバッテリーの割合です。
  `drain`フィールドに保存します。
  デフォルトは`1`です。

どちらか一方のキーだけを省略しても、テーブル全体を省略してもかまいません。
`drive`を更新して、これらのフィールドを使うようにします。

```moonscript
racer = RemoteControlCar "Bolt", {speed: 50, drain: 4}
racer\drive!
racer.distance  -- 50
racer.battery   -- 96

RemoteControlCar("Plain").speed  -- 20
```

## 5. 車の台数を数える

これまでに組み立てた車の台数を、`cars_built`というクラスプロパティで記録します。初期値は`0`です。

それぞれの車に`serial`フィールドを持たせます。最初に組み立てた車のシリアルは`1`、2台目は`2`、以降も同じように続きます。

`is_newest`メソッドを追加します。この車より後に組み立てられた車がなければ`true`を、そうでなければ`false`を返します。

```moonscript
-- assuming no cars have been built yet
first = RemoteControlCar "First"
second = RemoteControlCar "Second"

RemoteControlCar.cars_built  -- 2
first.serial                 -- 1
first\is_newest!             -- false
second\is_newest!            -- true
```

## 6. PINで車を守る

車のPINを保存する`set_pin`メソッドと、推測値を受け取り、それが車のPINと一致すれば`true`を返す`unlock`メソッドを追加します。
推測値が間違っている場合、またはPINが設定されていない場合、`unlock`は`false`を返します。

PINはプライベートでなければなりません。車のフィールドにもクラスのフィールドにも保存してはいけません。

```moonscript
car = RemoteControlCar "Zippy"
car\unlock "1234"   -- false
car\set_pin "1234"
car\unlock "0000"   -- false
car\unlock "1234"   -- true
```

## 7. リモコンのボタンを渡す

`button`メソッドを追加します。このメソッドは関数を返します。
その関数を引数なしで呼び出すと、メソッドを呼び出した車が走ります。

```moonscript
car = RemoteControlCar "Zippy"
press = car\button!

press!
press!
car.distance  -- 40
```
