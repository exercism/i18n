# 說明

Elena 是報紙工廠的新任品質經理。
她剛到公司不久，決定檢視工廠裡的一些流程，看看有哪些地方可以改善。
她發現技術人員目前都以人工進行許多品質檢查。
她看到了一個自動化的好機會，於是請你這位自由接案開發者寫一些軟體來監控機器。

## 1. 檢查房間的濕度

你的第一個任務是監控生產室的濕度。
已經有一個感測器會以百分比回報房間的濕度。

定義`humidity-check`程序，它接受濕度百分比。

- 如果濕度高於 70，使用`error`引發錯誤。
  它的 who 應該是`'humidity-check`，唯一的 irritant 是濕度。
  訊息內容由你決定。
- 否則回傳`#t`。

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. 檢查是否過熱

Elena 對你的第一項任務非常滿意，並請你監控機器的溫度。
你和技術人員 Greg 聊天時得知，如果機器的溫度超過 500°C，技術人員就會開始擔心過熱。

每台機器都有一個感測器，用來測量機器內部的溫度。
這個感測器非常敏感，經常會壞掉，這時技術人員就需要更換它。
損壞的感測器會回報`#f`，而不是溫度。

之後你需要對這兩個問題採取不同的反應，因此它們必須引發不同類型的例外。

定義`temperature-check`程序，它接受溫度。

- 如果感測器損壞，使用`assertion-violation`引發斷言違規，並把它的 who 設為`'temperature-check`。
- 如果溫度高於 500，使用`error`引發錯誤。
  它的 who 應該是`'temperature-check`，唯一的 irritant 是溫度。
- 否則回傳`#t`。

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. 定義機器錯誤

當機器出現問題時，你會希望用一個例外來回報所有問題。

定義`machine-error`記錄型別，包含兩個欄位：

- `humidity-problem`：表示濕度問題的符號，若沒有濕度問題則為`#f`；
- `temperature-problem`：表示溫度問題的符號，若沒有溫度問題則為`#f`。

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. 監控機器

現在把這些檢查整合起來。
定義`machine-monitor`程序，它接受濕度和溫度，並執行這兩項檢查。

- 如果`humidity-check`引發錯誤，濕度問題就是`'humidity-too-high`，否則為`#f`。
- 如果`temperature-check`引發斷言違規，溫度問題就是`'sensor-broken`；如果它引發錯誤，溫度問題就是`'overheating`；否則為`#f`。
- 如果有任何問題，引發一個包含這兩個問題的`machine-error`記錄。
- 如果一切正常，回傳`#t`。

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
