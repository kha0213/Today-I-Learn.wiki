200304 JQuery_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
<b>[https://api.jquery.com/category/selectors/](https://api.jquery.com/category/selectors/)</b>
## 0. JQuery 사용하기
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

## 2. JQuery 기본 양식
$(선택자).jquery문법 이다. 요소를 선택하는 방법을 알아보자.<br>
1. 엘리먼트오브젝터 <br>
   $(this) : 이것을 호출한 요소를 의미 $(document.body) (잘 안쓴다.)<br>
2. CSS선택자 방법 --주로 씀 <br>
ex) $('#dd') : id가 dd인 요소를 선택 $('a') : a태그 모두 <br>
   $('#aaa','#bbb') 이렇게 2개 요소 모두 선택할 수도 있다 <br>

## 3. 선택자 추가
1. :eq(2) - 인자와 인덱스가 동일한 엘리먼트를 찾아내는 선택자<br>
2. :gt(2) - 인자 보다 인덱스가 큰 엘리먼트를 찾아내는 선택자<br>
3. :lt(2) - 인자 보다 인덱스가 작은 엘리먼트를 찾아내는 선택자<br>
4. :even - 홀수의 인덱스 값을 가진 엘리먼트에 대한 선택자<br>
5. :odd - 짝수의 인덱스 값을 가진 엘리먼트에 대한 선택자<br>
6. :first - 첫 번째 인덱스 값을 가진 엘리먼트에 대한 선택자<br>
7. :last - 마지막 인덱스 값을 가진 엘리먼트에 대한 선택자<br>

ex) $('#list li:eq(2)') : id가 list인 것의 li자식중 3번째 엘리먼트(0부터 시작)<br>

## 4. 선택자 속성
속성은 []안에 쓴다
1. [target*="BC"] : 속성의 값에 BC가 포함된 엘리먼트를 찾는 선택자<br>
   ex) &lt;li target="ABCD"&gr; <br>
2. [target="DEFG"] : 속성의 값과 주어진 문자열이 일치하는 엘리먼트를 찾아내는 선택자<br>
3. [target!="DEFG"] : 속성의 값과 주어진 문자열이 <b>일치하지 않는</b> 엘리먼트를 찾아내는 선택자<br>
4. [target^="Hb"] : 속성의 값으로 Hb가 <b>처음</b> 등장하는 엘리먼트를 찾아내는 선택자<br>
5. [target$="H"] : 속성의 값으로 Hb가 <b>마지막으로</b> 등장하는 엘리먼트를 찾아내는 선택자<br>
6. [target] : target 속성이 존재하는 엘리먼트를 찾아내는 선택자 <br>
7. [target][id] : target속성과 id속성 둘다 존재하는 엘리먼트를 찾아내는 선택자<br>

## 5. form 선택자
1. [type="text"]  : 타입이 text인 폼 엘리먼트 선택자 <br>
2. [type="text"]:disable : 아래와 같다 <br>
3. [type="text"]:enable : disabled속성값이 enable인 엘리먼트를 찾는 선택자<br>
4. input:checked : 체크가 된 엘리먼트를 찾아내는 선택자<br>