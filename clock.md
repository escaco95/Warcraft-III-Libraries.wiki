## 적합한 워크래프트 버전
1.28.5


## 링크
[소스 코드(vJass)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Clock.j)

[TESH 인텔리센스(txt)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Clock.Intellisense.txt)


## 개요
기존 jass에서 timer와 timerdialog의 형태로 지원되었던 타이머, 타이머 창 기능을 하나로 통합하여 관리할 수 있는 개체입니다.<br>
```Objective-J
local timer t = CreateTimer()
local timerdialog td = CreateTimerDialog()
```
위 jass 코드는 clock 인스턴스를 사용하여 다음과 같이 구현하는 것으로, 동일한 결과물을 얻을 수 있습니다.<br>
```Objective-J
local clock c = CreateClock()
```
또한, 사용자의 개발 취향에 맞게 `struct method`와 `function`을 사용하여 인스턴스를 제어할 수 있습니다.<br>
```Objective-J
//
// 함수 호출을 기반으로 한 clock 개체 작업
//
scope UsingClockWithFunction initializer main
    private function OnClockExpired takes nothing returns nothing
        call DestroyClock( GetExpiredClock() )
    endfunction
    private function main takes nothing returns nothing
        local clock c = CreateClock()
        call ClockSetTitle( c, "임의의 타이머 창 제목" )
        call StartClock( c, 20.0, false, function OnClockExpired )
        call ClockDisplay( c, true ) // 또는, ShowClock( c )
    endfunction
endscope

//
// 메소드 호출을 기반으로 한 clock 개체 작업
//
scope UsingClockWithMethod initializer main
    private function OnClockExpired takes nothing returns nothing
        call clock.expired.destroy() // 또는, clock.getExpired()
    endfunction
    private function main takes nothing returns nothing
        local clock c = clock.create()
        set c.title = "임의의 타이머 창 제목" // 또는, c.setTitle( "임의의 타이머 창 제목" )
        call c.start( 20.0, false, function OnClockExpired )
        set c.visible = true  // 또는, c.display( true ), c.show()
    endfunction
endscope
```


***
[대문으로](https://github.com/escaco95/Warcraft-III-Libraries/wiki/%EB%8C%80%EB%AC%B8)