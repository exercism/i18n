# 소개

## 네임스페이스

기본적으로 Tcl의 프로시저와 최상위 변수는 전역 네임스페이스(`::`)에 있어요. 프로그램이 커지면 모든 것을 `::`에 넣는 방식은 이름 충돌의 위험이 커져요. 네임스페이스는 서로 관련된 명령과 변수를 별도의 스코프로 묶어 줘요. 다른 언어의 모듈이나 패키지와 아주 비슷해요.

### 네임스페이스 만들기 (`namespace eval`)

`namespace eval name script`를 사용하면 네임스페이스를 만들고(아직 없다면 새로 만들고) 그 안에서 `script`를 실행해요:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

`namespace eval` 안에서 `proc`은 `::`가 아니라 해당 네임스페이스에 명령을 정의해요. 네임스페이스 밖에서는 `math::double`이나 `::math::double`처럼 이름 앞에 `::`를 붙여서 명령을 호출해요. 같은 이름으로 `namespace eval`을 다시 호출하면 Tcl은 기존 네임스페이스를 다시 열고 그 안에서 새 스크립트를 실행해요.

### 네임스페이스 변수 (`variable`)

`namespace eval` 안에서 `variable`을 사용하면 네임스페이스 스코프 변수를 선언할 수 있고, `proc` 안에서 `variable`을 사용하면 그 네임스페이스 변수에 연결할 수 있어요:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

`proc` 안에서 `variable value`는 지역 이름 `value`를 `counter::value`에 연결해요. 이 변수는 프로시저가 정의된 네임스페이스의 변수이고, 호출한 쪽의 네임스페이스 변수가 아니에요.

### 명령과 앙상블 내보내기

호출하는 쪽이 `math::double`이나 `counter::next`를 직접 입력하게 하는 대신, `namespace export`와 `namespace ensemble create`를 사용하면 네임스페이스를 하위 명령을 가진 하나의 명령으로 노출할 수 있어요(`string`이나 `dict`처럼요):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

내보낸 명령만 `math` 앙상블의 하위 명령이 돼요. `helper`는 네임스페이스 안에서만 쓰이는 비공개 명령으로 남아요(`math::helper`). `namespace export`에 여러 명령을 나열하거나 `*`를 넘겨서 네임스페이스의 모든 명령을 내보낼 수 있어요.

### 가져오기와 현재 네임스페이스

`namespace import`를 사용하면 다른 네임스페이스에서 내보낸 명령을 현재 스코프로 바로 가져올 수도 있어요:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

네임스페이스나 프로시저 안에서 `namespace current`는 현재 네임스페이스의 정규화된 전체 이름을 반환해요(예: `::math`, `::`).
