200122 JavaScript_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.html에서 JavaScript 적용 
<pre>
html안에 어느 위치에서든 &lt;script&gt; &lt;/script&gt; 으로 사용가능하다.
</pre>
## 1.event
<pre>
단어 의미로는 [사건] javascript에서는 ~~할 때 라고 해석하는 것이 좋다.
예를 들면 onclick() (클릭했을 때) onkeydown() (키를 입력했을 때) 이고 그에 따라
실행될 내용을 입력해주면 된다. 
</pre>
## 2.event type
<pre>
이벤트는 크게 3가지 종류로 나뉜다.
(1)event target : 이벤트가 일어날 객체를 말한다.
(2)event type : 이벤트의 종류를 의미한다.
(3)event handler : 이벤트가 발생했을 때 동작하는 코드를 말한다.
어떤 버튼을 클릭했을 때 경고창이 뜨는 이벤트라면
버튼이 target, 클릭이 type, 경고창이 뜨는 동작이 handler 이다.
</pre>
## 3. Common HTML Events
<pre>
HTML안에서 value값으로 script값을 가지는 흔한 이벤트들이 있다.
(1)onchange : target이 변화될 때
(2)onclick : 클릭했을 때
(3)onmouseover : 마우스 포인터가 요소 안으로 들어올 때
(4)onmouseout :	마우스 포인터가 요소 밖으로 나갈 때
(5)onkeydown : 키보드 입력 시
(6)onload : 브라우저에 해당 페이지 로딩이 끝났을 때
</pre>
모든 event는 w3에 있다.
[https://www.w3schools.com/tags/ref_eventattributes.asp](https://www.w3schools.com/tags/ref_eventattributes.asp)

