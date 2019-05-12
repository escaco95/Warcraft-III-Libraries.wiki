## 적합한 워크래프트 버전
1.28.5


## 링크
[소스 코드(vJass)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/CommonVJ.j)

[TESH 인텔리센스(txt)](https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/CommonVJ.Intellisense.txt)


## 개요
편리하지만, 어딘가 나사가 하나씩 빠져있는 BJ(Blizzard.j) 내장함수의 기능을 개선하고, 코드의 가독성과 직관성을 높이기 위해 제작된 native 래퍼 라이브러리입니다.<br>
`CommonVJ`에서 개선된 대표적인 BJ 기능으로는 `BJDebugMsg( string message )`를 예시로 들 수 있겠습니다.<br>
```Objective-J
function BJDebugMsg takes string msg returns nothing
    local integer i = 0
    loop
        call DisplayTimedTextToPlayer(Player(i),0,0,60,msg)
        set i = i + 1
        exitwhen i == bj_MAX_PLAYERS
    endloop
endfunction
```
위 BJ 코드는 권장 대체함수인 `VJDebugMsg( string message )`를 사용하여 12배 이상 빠른 처리속도를 갖는 동일한 결과물을 얻을 수 있습니다.<br>
```Objective-J
function VJDebugMsg takes string message returns nothing
    call DisplayTextToPlayer(GetLocalPlayer(),0.00,0.00,message)
endfunction
```


## 업데이트 로그
### 190512.1606
```
함수 추가 CreateUnitsVJ( integer amount, player id, integer unitid, real x, real y, real face )
인텔리센스와 소스 코드 통합
```
***
[대문으로](https://github.com/escaco95/Warcraft-III-Libraries/wiki/Home)