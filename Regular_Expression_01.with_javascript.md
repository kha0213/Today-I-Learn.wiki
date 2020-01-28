200129 Regular_Expression_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
***
[[참조]정규표현식 설명](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/%EC%A0%95%EA%B7%9C%EC%8B%9D)
## 1.정규표현식 뜻
<pre>
정규 표현식은 문자열에 나타는 특정 문자 조합과 대응시키기 위해 사용되는 패턴이다. 
자바스크립트에서, 정규 표현식 또한 객체이다. 
여기선 javascript에서의 정규표현식만 공부해보겠다
</pre>
## 2.정규표현식 패턴만들기
<pre>
(1) /로 감싸는 패턴이다. ex) var re = /ab+c/;
(2) RegExp 객체의 생성자 함수를 호출하는 방법이다.
    ex) var re = new RegExp("ab+c");
</pre>