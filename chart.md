## 적합한 워크래프트 버전
1.28.5


## 링크
[소스 코드(vJass)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Chart.j)

[TESH 인텔리센스(txt)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Chart.Intellisense.txt)


## 개요
기존 jass에서 multiboard, multiboarditem의 형태로 지원되었던 멀티보드 기능을 누수 없이 직관적으로 관리할 수 있는 개체입니다.<br>
```Objective-J
local multiboard b = CreateMultiboard()
local multiboarditem t = MultiboardGetItem( b, 4, 0 ) // Y,X 순서
```
위 jass 코드는 chart 인스턴스를 사용하여 다음과 같이 구현하는 것으로, 동일한 결과물을 얻을 수 있습니다.<br>
```Objective-J
local chart c = CreateChart()
loacl chartitem t = ChartGetItem( c, 0, 4 ) // X,Y 순서
```
또한, 사용자의 개발 취향에 맞게 `struct method`또는 `function`을 사용하여 인스턴스를 제어할 수 있습니다.<br>
```Objective-J
//
// 함수 호출을 기반으로 한 chart 개체 작업
//
scope UsingChartWithFunction initializer main
    private function AtLeast0sPassed takes nothing returns nothing
        local chart c = CreateChart()
        call ChartSetSize( c, 4, 4 )
        call ChartSetTitle( c, "제목" )
        call ChartSetItemsStyle( c, false, true )
        call ChartSetColumnStyle( c, 0, true, true )
        call ChartSetColumnValue( c, 0, "값" )
        call ChartSetItemValue( c, 0, 0, "내용" )
        call ShowChart(c)
    endfunction
    private function main takes nothing returns nothing
        // 멀티보드 개체는 로딩 직후에 생성되거나 초기화될 수 없습니다.
        // (워크래프트 결함)
        local trigger t = CreateTrigger()
        call TriggerRegisterTimerEvent(t,0.0,false)
        call TriggerAddAction(t,function AtLeast0sPassed)
        set t = null
    endfunction
endscope

//
// 메소드 호출을 기반으로 한 chart 개체 작업
//
scope UsingChartWithMethod initializer main
    private function AtLeast0sPassed takes nothing returns nothing
        local chart c = chart.create()
        call c.setSize( 4, 4 )
        set c.title = "제목"
        call c.setStyles( false, true )
        call c.column(0).setStyles( true, true )
        set c.column(0).values = "값"
        set c[0][0].value = "내용"
        set c.visible = true
    endfunction
    private function main takes nothing returns nothing
        // 멀티보드 개체는 로딩 직후에 생성되거나 초기화될 수 없습니다.
        // (워크래프트 결함)
        local trigger t = CreateTrigger()
        call TriggerRegisterTimerEvent(t,0.0,false)
        call TriggerAddAction(t,function AtLeast0sPassed)
        set t = null
    endfunction
endscope
```


***
[Home](https://github.com/escaco95/Warcraft-III-Libraries/wiki/Home)