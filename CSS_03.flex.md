200117 CSS_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.flex 배경
<pre>
layout을 table, float로 하다가 보다 편하고 직관적으로 배치 할 수 있게 등장
기본 layout이 수직에 편한것에 flex는 수평적으로도 쉽게 배치 할 수 있다.
주로 container(겉에 박스) 와 items(안에 배치할 내용)으로 선언한다.
</pre>
## 1.flex 선언과 명령어
<pre>
[☆]display:flex; 로 선언 이후 명령어는 flex-xxx 이렇게 온다
-direction:flex 하위요소가 배치되는 방법을 선언. reverse도 가능
-basis : 해당 flex의 direction의 기본 크기를 결정 (행 또는 열의 크기가 변경)
-grow : container안에 items을 여백없이 채우고 싶을때 -grow:1;을 한다. (숫자로 차지하는 영역 지정가능)
-shrink : 화면을 줄일 때 가장 큰 영역이 줄어드는 것이 아닌 끝에서부터 없어지게 함(직관적이지 않음)
</pre>