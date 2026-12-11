# 지시 사항

마을에 새 시 동호회가 문을 열었어요. 한번 참석해 볼까 생각 중이죠.
예전에 몇 가지 사건이 있었기 때문에, 이 동호회에는 아주 까다로운 출입 규칙이 있어요. 들어가려면 먼저 이 규칙을 익혀야 해요.

시 동호회에는 앞문과 뒷문, 두 개의 문이 있고 둘 다 경비가 지키고 있어요.
들어가려면 그날의 비밀번호를 알아내야 해요.

비밀번호는 항상 시를 바탕으로 만들어지고, 두 단계를 거쳐 알아낼 수 있어요:

1. 경비가 시를 한 줄씩 읊어 주면, 그 줄에서 알맞은 글자로 응답해요.
2. 그다음 경비가 지금까지 응답한 글자를 한꺼번에 알려 주면, 정해진 형식에 맞춰 종이에 적어요.

구체적인 방법은 어느 문으로 들어가느냐에 따라 달라요.

## 1. 문장의 첫 글자 가져오기

앞문 비밀번호에 쓸 글자를 알아내려면, 경비가 읊어 주는 시의 각 줄에서 첫 글자로 응답해야 해요.

멋진 비밀번호가 나오도록, 시 동호회 회원들은 **아크로스틱** 시를 즐겨 써요.
각 문장의 첫 글자를 모으면 하나의 단어가 된다는 뜻이에요.
회원들이 가장 좋아하는 작가 중 한 명인 Michael Lockwood의 예시를 볼까요:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

경비가 `Stands so high`를 읊으면 `S`로 응답해요.
경비가 `Huge hooves too`를 읊으면 `H`로 응답해요.

시의 한 줄을 인자로 받아 그 줄의 첫 번째 문자를 반환하는 `frontDoorResponse` 프로시저를 정의해요.

```tcl
frontDoorResponse "Stands so high"
# => S
```

## 2. 단어의 첫 글자를 대문자로 만들기

이제 올바른 글자를 모두 모았으니, 앞문 비밀번호를 얻으려면 그 단어의 첫 글자를 바르게 대문자로 고쳐 주기만 하면 돼요.

문자열(1번 문제에서 찾은 글자를 합친 것)을 받아 올바르게 대문자화해서 반환하는 `frontDoorPassword` 프로시저를 정의해요. 첫 문자는 대문자로, 나머지 문자는 모두 소문자로요.

```tcl
frontDoorPassword "SHIRE"
# => Shire

frontDoorPassword "shire"
# => Shire
```

## 3. 문장의 마지막 글자 가져오기

뒷문 비밀번호에 쓸 글자를 알아내려면, 경비가 읊어 주는 시의 각 줄에서 마지막 글자로 응답해야 해요.

시 동호회 회원들은 정말 영리해요.
앞에서 언급한 시는 **텔레스티시**이기도 해요. 각 문장의 마지막 글자를 모아도 하나의 단어가 만들어진다는 뜻이죠:

```text
Stands so high
Huge hooves too
Impatiently waits for
Reins and harness
Eager to leave
```

경비가 `Stands so high`를 읊으면 `h`로 응답해요.
경비가 `Huge hooves too`를 읊으면 `o`로 응답해요.

가끔은 경비가 분위기를 살리려고 줄의 맨 앞이나 맨 뒤에서 공백으로 잠깐 쉬는 경우도 있어요.
올바른 글자를 얻으려면 그런 공백은 무시해야 해요.

시의 한 줄을 인자로 받아 그 줄에서 공백이 아닌 마지막 문자를 반환하는 `backDoorResponse` 프로시저를 정의해요.

```tcl
backDoorResponse "Stands so high"
# => h

backDoorResponse "Stands so high   "
# => h
```

## 4. 예의를 갖추기

시 동호회에 뒷문으로 들어가려면 특히 예의를 갖춰야 해요.
그래서 이번에는 단어를 올바르게 대문자화하고 끝에 `", please"`를 붙여야 비밀번호가 완성돼요.

문자열(3번 문제에서 찾은 글자를 합친 것)을 받아, 대문자화한 비밀번호의 공손한 버전을 반환하는 `backDoorPassword` 프로시저를 정의해요.

```tcl
backDoorPassword "horse"
# => Horse, please
```
