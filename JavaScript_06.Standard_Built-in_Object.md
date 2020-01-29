200129 JavaScript_06
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.Standard_Built-in_Object(표준내장객체)란?
<pre>
자바스크립트가 기본적으로 가지고 있는 객체들을 의미한다.
우리가 이용하기위해 만든 객체는 사용자 정의 객체이다.
</pre>
[[참조]표준내장객체설명](https://poiemaweb.com/js-built-in-object)<br>
## 1.표준내장객체 종류
<pre>
(1)Object : 최상위 객체이다 모든 객체는 Object의 하위객체이다.
(2)Function : javascript에서 모든 함수는 Function 객체이다
(3)Array : 배열관련 객체이다.
Array.sort();로 정렬할 수 있지만 문자열 정렬이라 숫자 정렬은 콜백함수 지정을 해야한다.
ex) Array.sort(function(left,right){
    return right - left;
});
(4)String : 문자열 관련 객체이다. 문자열과 관련된 메소드를 가지고 있다.
(5)Boolean : true or false만 가지고있다. boolean 값으로 변환시켜준다.
(6)Number : 숫자관련 객체이다. new 연산자를 붙이지 않으면 원시 타입 숫자를
반환한다. +-Infinity와 NaN(숫자가아님)이외엔 다 숫자이고 정수형을 따로 
구분하지 않는다.
(7)Math : 수학적인 연산 관련 객체이다. 여러가지 메소드가 있다.
(8)Date : 날짜형 관련 객체이다. 시간을 이용할 때 쓴다.
(9)RegExp : 정규표현식 관련 객체이다. 긴 문자의 추출,검색,치환 등에 이용한다.
(특히 유효성 검사에 많이 이용됨)
</pre>