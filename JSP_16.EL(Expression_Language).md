200218 JSP_16
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. Expression Language란?
<pre>
표현식 또는 액션태그를 대신해서 값을 표현하는 언어입니다.
ex) &lt;%=value%&gt;   ---->   ${value}
</pre>

## 2.EL의 예제
<pre>
(1)&lt;%=value%&gt;   ---->   ${value}
value값엔 정수,실수형 다 가능하다
※EL엔 java의 연산자 모두 가능하다.
(2)&lt;jsp:getProperty name="member" property="name"/>   ---> ${member.name}
액션태그도 사용 가능하다
</pre>

## 3.EL의 내장객체 사용
<pre>
(1)pageScope: page객체를 참조하는 객체
(2)requestScope: request객체를 참조하는 객체
(3)sessionScope: session객체를 참조하는 객체
(4)applicationScope: application객체를 참조하는 객체
(5)param: 요청 파라미터를 참조하는 객체
(6)paramValues: 요청 파라미터(배열)을 참조하는 객체
(7)initParam: 초기화 파라미터를 참조하는 객체
(8)cookie: cookie객체를 참조하는 객체
</pre>