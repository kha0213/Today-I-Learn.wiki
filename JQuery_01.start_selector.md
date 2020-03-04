200304 JQuery_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.JQuery 사용하기
<b>jQuery란?</b> <br>
엘리먼트를 선택하는 강력한 방법과 선택된 엘리먼트들을 효율적으로 제어할 수 있는 <br>
다양한 수단을 제공하는 자바스크립트 라이브러리<br>
사용하기 위해 js파일을 다운로드 받거나 src에 url을 입력해야한다.<br>
<pre>
&lt;script
  src="https://code.jquery.com/jquery-3.4.1.min.js"
  integrity="sha256-CSXorXvZcTkaix6Yvo6HppcZGetbYMGWSFlBw8HfCJo="
  crossorigin="anonymous"&gt;&lt;/script&gt;
&lt;script&gt;
</pre>
를 입력하자

## 1. JQuery 기본 문법
script 태그 안에 JQuery문법을 쓰면 된다. <br>
<b>$(엘리먼트오브젝터||'선택자').문법</b>  <br>
<b>jQuery(엘리먼트오브젝터||'선택자').문법</b> (이것도 같은 것이다 혹시 충돌을 우려할 경우 이렇게 쓴다.)<br>
!!아니면 충돌을 고려할 경우 $를 함수의 지역변수로 사용한다.<br>

<pre>
ex)
(function($){
  $('body').html('Hello world');
})(jQuery)
</pre>

## 2.JQuery 선택자
1.엘리먼트오브젝터 <br>
$(this) : 이것을 호출한 요소를 의미 $(document.body) (잘 안쓴다.)<br>
2.선택자 방법 --주로 씀 <br>
ex) $('#dd') : id가 dd인 요소를 선택 $('a') : a태그 모두 <br>
$('#aaa','#bbb') 이렇게 2개 요소 모두 선택할 수도 있다 <br>