200124 JavaScript_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.function
<pre>
javascript에서 모든 함수는 function에서 호출한다.
기본형은 function(변수){실행할문장} 이고 function자체를 변수에 넣을 수도 있다. (이건 익명 function)
function sum(i,j){return i+j;} 이면 sum함수를 만들고 변수 2개가 필요하다.
sum(1,2)하면 return값이 3이 된다.
</pre>
## 2.argument객체
<pre>
arguments객체는 함수에 전달된 인수에 해당하는 Array 형태의 객체이다.
argument객체를 사용하여 함수 내에서 함수의 인수를 참조할 수 있다.
이를 이용하여 가변객체를 만들 수 있다.
function f(a,b,c){여기서 argument[0]='a'이다.}
-----------------------------
[속성으로는 4가지가 있다.]
arguments: 현재 실행 중인 함수에 전달된 인수를 포함하는 배열 같은 객체.
arguments.callee  : 현재 실행 중인 함수.
arguments.caller  : 현재 실행 중인 함수를 호출한 함수.
arguments.length: 함수에 전달된 인수의 수.
</pre>
## 3.내부함수
<pre>
함수의 충돌을 막기 위해 함수 안에 함수를 선언하는 것이다. 
변수와 마찬가지로
전역함수보다 내부함수가 우선시된다.
</pre>
## 4.콜백_클로져함수
<pre>
매개변수에 넣어 전달된 함수를 콜백함수하고 한다.
ex) function(callback){
    return function closure(){}
}
리턴된 함수를 클로져함수라고 한다.
</pre>