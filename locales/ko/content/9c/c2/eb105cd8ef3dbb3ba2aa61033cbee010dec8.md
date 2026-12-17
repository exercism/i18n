# 지침

Elena는 신문을 만드는 공장의 새 품질 관리자예요.
회사에 막 합류한 참이라, 공장의 여러 공정을 살펴보며 무엇을 개선할 수 있을지 알아보기로 했어요.
Elena는 기술자들이 품질 검사를 손으로 직접 많이 하고 있다는 걸 알게 됐어요.
자동화할 좋은 기회라고 생각한 Elena는 프리랜서 개발자인 여러분에게 기계를 모니터링할 소프트웨어를 만들어 달라고 부탁해요.

## 1. 방의 습도 수준 확인하기

첫 번째 임무는 생산실의 습도 수준을 모니터링하는 거예요.
이미 센서가 방의 습도를 백분율로 알려 주고 있어요.

습도 백분율을 받는 `humidity-check` 프로시저를 정의해요.

- 습도가 70보다 높으면 `error`로 오류를 발생시켜요.
  who는 `'humidity-check`여야 하고, irritant는 습도 하나만 있어야 해요.
  메시지는 자유롭게 정해요.
- 그렇지 않으면 `#t`를 반환해요.

```scheme
(humidity-check 60)   ; => #t
(humidity-check 100)  ; raises an error, with the irritant 100
```

## 2. 과열 확인하기

Elena는 첫 과제 결과가 아주 마음에 들어서, 이번에는 기계의 온도를 모니터링해 달라고 해요.
기술자인 Greg과 이야기를 나누다가, 기계의 온도가 500°C를 넘으면 기술자들이 과열을 걱정하기 시작한다는 걸 알게 돼요.

각 기계에는 내부 온도를 측정하는 센서가 있어요.
센서는 매우 민감해서 자주 고장 나고, 그러면 기술자들이 센서를 교체해야 해요.
고장 난 센서는 온도 대신 `#f`를 보고해요.

나중에 두 문제에 서로 다르게 대응해야 하니, 두 문제는 서로 다른 종류의 예외를 발생시켜야 해요.

온도를 받는 `temperature-check` 프로시저를 정의해요.

- 센서가 고장 났으면 `assertion-violation`으로 어서션 위반을 발생시켜요. who는 `'temperature-check`예요.
- 온도가 500보다 높으면 `error`로 오류를 발생시켜요.
  who는 `'temperature-check`여야 하고, irritant는 온도 하나만 있어야 해요.
- 그렇지 않으면 `#t`를 반환해요.

```scheme
(temperature-check 500)  ; => #t
(temperature-check #f)   ; raises an assertion violation
(temperature-check 800)  ; raises an error, with the irritant 800
```

## 3. 기계 오류 정의하기

기계에 문제가 생겼을 때, 모든 문제를 한 번에 알려 주는 하나의 예외가 있으면 좋겠어요.

두 개의 필드를 가진 `machine-error` 레코드 타입을 정의해요.

- `humidity-problem`: 습도 문제를 가리키는 심볼, 또는 습도 문제가 없으면 `#f`;
- `temperature-problem`: 온도 문제를 가리키는 심볼, 또는 온도 문제가 없으면 `#f`.

```scheme
(define problem (make-machine-error #f 'overheating))

(machine-error-humidity-problem problem)     ; => #f
(machine-error-temperature-problem problem)  ; => overheating
(machine-error? problem)                     ; => #t
```

## 4. 기계 모니터링하기

이제 검사들을 하나로 합쳐 봐요.
습도와 온도를 받아 두 검사를 모두 실행하는 `machine-monitor` 프로시저를 정의해요.

- `humidity-check`가 오류를 발생시켰다면 습도 문제는 `'humidity-too-high`이고, 그렇지 않으면 `#f`예요.
- `temperature-check`가 어서션 위반을 발생시켰다면 온도 문제는 `'sensor-broken`이고, 오류를 발생시켰다면 `'overheating`이며, 그렇지 않으면 `#f`예요.
- 문제가 하나라도 있으면 두 문제를 담은 `machine-error` 레코드를 예외로 발생시켜요.
- 모든 게 괜찮으면 `#t`를 반환해요.

```scheme
(machine-monitor 42 450)  ; => #t
(machine-monitor 42 550)  ; raises a machine-error with the problems #f and overheating
(machine-monitor 82 #f)   ; raises a machine-error with the problems humidity-too-high and sensor-broken
```
