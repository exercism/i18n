# 说明

你在为学校的话剧管理道具台。道具是一份映射，把每个道具的名称对应到它的数量。

帷幕升起之前，演员们会过来问某个道具能不能拿。你查一下道具表，把结果告诉他们，这时还不会真的把东西递出去。这些任务都不会修改这份映射。

三个任务都要写在`MISSING_PROPS`类里。

## 1. 我们有多少个？

返回某个道具的数量。如果这个道具根本不在道具表上，就抛出字符串`"Unknown prop: "`加上它的名称。

```sather
MISSING_PROPS::count_of(props, "crown")
-- => 2

MISSING_PROPS::count_of(props, "sword")
-- raises "Unknown prop: sword"
```

注意区分“数量为零”和“根本没有这件道具”。数量记为零的道具是已知的，只是用完了。

## 2. 能拿走一个吗？

返回拿走一个之后会剩下多少个。不要修改映射，这只是一次检查。如果这个道具在表上，但已经一个也不剩，就抛出`"Out of "`加上它的名称。

```sather
MISSING_PROPS::take_one(props, "crown")
-- => 1

MISSING_PROPS::take_one(props, "lantern")
-- raises "Out of lantern"
```

根本不在道具表上的道具，同样应该抛出`"Unknown prop: ..."`，而且这条消息你不该写两遍。

## 3. 汇报

无论发生什么，都返回一条消息，而不是抛出。这是要念给那位演员听的答复，而且像任务 2 一样，它不会改动映射。

```sather
MISSING_PROPS::report(props, "crown")
-- => "Took crown, 1 left"

MISSING_PROPS::report(props, "lantern")
-- => "Out of lantern"

MISSING_PROPS::report(props, "sword")
-- => "Unknown prop: sword"
```

当可以拿走一个时，消息由`"Took "`、名称、`", "`、将会剩下的数量和`" left"`组成。不能拿走时，消息就与原本要抛出的内容完全一致。
