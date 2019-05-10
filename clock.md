# clock
### 적합한 워크래프트 버전
1.28.5
### 다음의 언어로 작성됨
vJass

## 링크
### 소스 코드
https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Clock.j
### TESH 인텔리센스
https://github.com/escaco95/Warcraft-III-Libraries/blob/escaco/2019/Clock.Intellisense.txt
## 개요
기존 jass에서 timer와 timerdialog의 형태로 지원되었던 타이머, 타이머 창 기능을 하나로 통합하여 관리할 수 있는 개체입니다.<br>
```
local timer t = CreateTimer()
local timerdialog td = CreateTimerDialog()
```
위 jass 코드는 clock 인스턴스를 사용하여 다음과 같이 구현하는 것으로, 동일한 결과물을 얻을 수 있습니다.<br>
```
local clock c = CreateClock()
```
***
