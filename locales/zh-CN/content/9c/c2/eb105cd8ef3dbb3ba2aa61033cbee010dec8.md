# 说明

Elena 是一家报社工厂新上任的质量经理。她刚到公司不久，就决定检查一下工厂里的一些流程，看看有哪些地方可以改进。她发现技术人员要手动做大量的质量检查。她觉得这是个实现自动化的好机会，于是请你这位自由职业开发者写一些软件来监控机器。

## 1. 检查房间的湿度

你的第一个任务是监控生产车间的湿度。已经有一个传感器会报告房间的湿度，以百分比表示。

定义一个`humidity-check`过程，它接收湿度百分比。

- 如果湿度高于 70，就用`error`抛出一个错误。
  它的 who 应为`'humidity-check`，唯一的 irritant 是该湿度。
  错误消息由你决定。
- 否则，返回`#t`。

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. 检查过热

Elena 对你的第一项任务非常满意，又请你监控机器的温度。在和一位名叫 Greg 的技术人员聊天时，你了解到：如果某台机器的温度超过 500°C，技术人员就会开始担心过热。

每台机器都有一个测量其内部温度的传感器。这个传感器非常灵敏，经常坏掉，坏了技术人员就得更换。损坏的传感器报告的是`#f`，而不是温度。

之后你需要对这两个问题做出不同的反应，所以它们必须抛出不同类型的异常。

定义一个`temperature-check`过程，它接收温度。

- 如果传感器损坏，用`assertion-violation`抛出一个断言违规，其 who 为`'temperature-check`。
- 如果温度高于 500，就用`error`抛出一个错误。
  它的 who 应为`'temperature-check`，唯一的 irritant 是该温度。
- 否则，返回`#t`。

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. 定义机器错误

当机器出现问题时，你希望用一个异常就能报告所有问题。

定义一个`machine-error`记录类型，包含两个字段：

- `humidity-problem`：一个表示湿度问题的符号，如果没有则为`#f`；
- `temperature-problem`：一个表示温度问题的符号，如果没有则为`#f`。

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. 监控机器

现在把各项检查结合起来。
定义一个`machine-monitor`过程，它接收湿度和温度，并运行这两项检查。

- 如果`humidity-check`抛出了错误，湿度问题就是`'humidity-too-high`，否则为`#f`。
- 如果`temperature-check`抛出了断言违规，温度问题就是`'sensor-broken`；如果它抛出了错误，温度问题就是`'overheating`；否则为`#f`。
- 如果存在任何问题，就抛出一个`machine-error`记录，其中保存这两个问题。
- 如果一切正常，返回`#t`。

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
