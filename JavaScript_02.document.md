200123 JavaScript_02
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.document 객체(DOM객체)
<pre>
Document객체는 웹 페이지 그 자체를 의미한다.
웹 페이지의 HTML 요소와 관련된 작업을 할 때 document 객체부터 시작한다.
</pre>
## 2.document method
<pre>
크게 4가지의 메소드로 구분된다
 - HTML 요소의 선택
 - HTML 요소의 생성
 - HTML 이벤트 핸들러 추가
 - HTML 객체의 선택
</pre>
### 2-1.HTML 요소의 선택
<pre>
여러개를 선택할 수 있는 경우는 무조건 배열로 가져온다!!
(**하나만 선택하는 상태여도 배열로 가져온다.)
document.getElementsByTagName(tag이름) : 해당 tag를 모두 선택
document.getElementById(id이름) : 해당 id의 요소를 선택함.
document.getElementsByClassName(class이름) : 해당 클래스에 속한 요소를 모두 선택함
document.getElementByName(name속성값) :	해당 name 속성값을 가지는 요소를 모두 선택함.
document.querySelector(선택자) : 해당 선택자로 선택되는 요소를 하나 선택함.
document.querySelectorAll(선택자) : 해당 선택자로 선택되는 요소를 모두 선택함.
</pre>
### 2-2 HTML 요소의 생성
<pre>
document.createElement(HTML요소) : 지정된 HTML 요소를 생성함.
document.write(텍스트) : HTML 출력 스트림을 통해 텍스트를 출력함.
</pre>
### 2-3 HTML 이벤트 핸들러 추가
<pre>
document.getElementById(아이디).onclick = function(){ 실행할 코드 }
마우스 클릭 이벤트와 연결될 이벤트 핸들러 코드를 추가함.
**onclick 자리에 다른 메소드 가능
</pre>
### 2-4 HTML 객체의 선택
<pre>
document. 뒤에 원하는 객체를 쓰면 선택된다.
forms , images, links 등등 많은 선택을 할 수 있다.
필요할 때 검색하면서 하자
</pre>
[[참조]http://tcpschool.com/javascript/js_dom_document](http://tcpschool.com/javascript/js_dom_document)

## 3.document 화면에 추가하는방법
<pre>
.createElement('h1'); // h1태그를 추가(추가 후 등록해야한다.
h1.appendChild(child); // h1에 child를 추가(child는 이미지도, 텍스트도 가능하다)
append는 추가이고 innerHTML은 바꾸는 메소드이다
</pre>