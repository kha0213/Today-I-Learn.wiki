200129 JavaScript_07
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.window객체란?
<pre>
window객체는 모든 객체의 조상이다. 전역객체이어서
window는 생략 가능하다. ex)window.parseInt()를 parseInt()만 해도 된다.
우리가 선언하는 변수도 모두 window객체로 들어간다.
대표적인 메소드를 알아보자.
window.close() : 현재 창 닫기.
window.open(URL, name, specs, replace) : 새 창 열기
</pre>

## 2.window객체 하위모델
<pre>
(1)location객체
 .href='주소' : 주소로 이동한다.
 .replace() : 주소로 이동한다.(이전 페이지 기록이 남지 않는다.)
(2)navigator객체
(3)history객체
 .back() : 이전페이지로(뒤로가기버튼과 똑같다.)
 .forward() : 다음페이지로
 .go(int) : int만큼 페이지 이동합니다. ex)1은 다음 -1은 전
(4)screen객체
화면에 대한 정보를 알려줌 width,height..등등 정보를 가지고있음
(5)document객체
</pre>
[document는 여기서 학습](https://github.com/kha0213/Today-I-Learn/wiki/JavaScript_02.document)