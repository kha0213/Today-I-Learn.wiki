200218 JSP_16
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[EL, JSTL 설명](https://victorydntmd.tistory.com/156)<br>
## 1. Expression Language란?
<pre>
표현식 또는 액션태그를 대신해서 값을 표현하는 언어입니다.
ex) &lt;%=value%&gt;   ---->   ${value} 로 간단히 값을 표현합니다.
EL사용은 기본적으로 되어있지만 만약 안되면 페이지 상단에 아래 내용을 입력하세요
%lt;%@ pageisELlgnored="false" contentType="text/html:charset=utf-8"%>
※EL은 값이 null인 경우 출력하지 않는다.
</pre>

## 2.EL의 예제
<pre>
(1)&lt;%=value%&gt;   ---->   ${value}
value값엔 정수,실수형 다 가능하다
(2)&lt;jsp:getProperty name="member" property="name"/>   ---> ${member.name}
액션태그도 사용 가능하다
</pre>
## 3.EL의 연산자
<pre>
. : 빈 또는 맵에 접근하기 위한 연산자
[ ] : 배열 또는 리스트에 접근하기 위한 연산자
( ) : 연산할 때 우선 순위를 주려고 할 때 사용
X ? a:b : X의 조건이 만족하면 a를 리턴, 만족하지 않으면 b를 리턴
empty : 값이 NULL 일 경우 true를 반환함
not empty : 값이 NULL 일 경우 false를 반환함
+ : 더하기 연산자
- : 빼기 연산자
* : 곱하기 연산자
/ 또는 div : 나누기 연산자
% 또는 mod : 나머지 연산자
&& 또는 and : 모두 만족하면 true 그렇지 않으면 false 반환
|| 또는 or : 하나라도 만족하면 true 그렇지 않으면 false 반환
! 또는 not : 값을 만족하지 않으면 true 만족하면 false 반환
== 또는 eq : 값이 같으면 true 그렇지 않으면 false 반환
!= 또는 ne : 값이 다르면 true 그렇지 않으면 false 반환
< 또는 lt : 보다작다
> 또는 gt : 보다크다
<= 또는 le : 같거나 작다
>= 또는 ge : 같거나 크다
</pre>
## 4.EL의 내장객체 사용
<pre>
(1)pageScope: page객체를 참조하는 객체 ex) ${pageScope.name} page객체의 getAttribute("name")을 가져옴
(2)requestScope: request객체를 참조하는 객체
(3)sessionScope: session객체를 참조하는 객체
(4)applicationScope: application객체를 참조하는 객체
!!! 모든 Scope객체이름은 생략 가능하다. ${name} 가능

(5)param: 요청 파라미터를 참조하는 객체
ex) 이전페이지에서 form태그의 name으로 넘어온 값을
${param.name}으로 바로 가져 올 수 있다.
${param["name"]} paramName에 띄어쓰기 되어있으면 이 방법 사용
(6)paramValues: 요청 파라미터(배열)을 참조하는 객체
(7)initParam: 초기화 파라미터를 참조하는 객체
(8)cookie: cookie객체를 참조하는 객체
</pre>