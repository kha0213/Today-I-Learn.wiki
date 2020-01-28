200129 Regular_Expression_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
***
[[생활코딩]정규표현식이란?](https://opentutorials.org/course/909/5142)<br>
[[참조]정규표현식 뜻 설명](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/%EC%A0%95%EA%B7%9C%EC%8B%9D)<br>
[[참조]정규표현식 기호설명](https://heropy.blog/2018/10/28/regexp/)
[정규표현식 테스트 사이트](http://gskinner.com/RegExr/)<br>
[정규표현식을 시각화해서 보여주는 도구](http://www.regexper.com/)<br>
[정규표현식의 도움말과  사례](http://www.regexr.com/)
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
## 3.정규표현식에서의 특수문자
<pre>
var re = /ab/; 면 ab를 패턴화 한 것이다.
/a./ 이면 a다음에 어떤문자든지 하나 올 수 있다.
</pre>
## 4.정규표현식 method
![정규표현식_method](https://user-images.githubusercontent.com/56239469/73263988-13134d80-4215-11ea-8328-51be7e7354ae.png)
<pre>
정규표현식의 활용은 크게 3가지로 나뉜다.
추출,찾기,치환
RegExp라는 패턴을 만들었다고 가정하자.
(1)RegExp.exec(string);
string 안의 RegExp의 패턴을 찾아 배열로 추출한다. 없으면 null값이 리턴된다.

(2)RegExp.test(string);
string 안의 RegExp의 패턴이 있으면 true, 없으면 false를 리턴한다.

(3)string.match(RegExp);
exec랑 비슷하지만 string객체로 시작하는것이 다르다.
string 안의 RegExp의 패턴을 찾아 배열로 추출한다. 없으면 null값이 리턴된다.

(4)string.replace(RegExp, 'A');
치환이다. string안의 RegExp패턴대신에 A로 치환한다.
</pre>

## 4.정규표현식의 플래그
<pre>
정규표현식 패턴뒤에 i를 입력하면 대소문자 구분없이 패턴을 찾아준다.
ex) var oi=/a/i; 이면 a뿐만아니라 A도 패턴에 적용된다.

정규표현식 패턴뒤에 g를 입력하면 해당되는 패턴 전부를 배열에 담아 리턴한다.
ex) var og=/a/g; 이면 해당되는 a전부 배열에 담아준다.(g없으면 하나만 담는다.)

기타플래그
m : 여러 줄 일치
u : 유니코드
y : lastIndex 속성으로 지정된 인덱스에서만 1회 일치
**플래그는 같이 쓸 수 있다.
</pre>