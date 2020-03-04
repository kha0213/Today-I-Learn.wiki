200306 JQuery_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## JQuery function 사용법
$('선택자').함수();
기본 script안에 $(여기 안에 함수를 쓴다);

$('선택자').함수();
  1. hide() : 어떤 요소를 숨긴다 hide('slow')나 fast나 숫자를 넣을 수 있다.
  2. show() : 어떤 요소를 보이게한다.
  3. toggle() : toggle한다. 안보인건 보이게 보인건 안보이게 할 수있다.
[toggle api](https://api.jquery.com/toggle/#toggle-duration-complete)<br>
  4. html()  해당 선택자 안에 html코드 삽입★
이전에 엘리먼트의 html은 사라지기 때문에 추가만 원하면  <br>
$('#ab').html($('#ab).html()+'Hi'); 이런식으로 쓸 수 있다. (append도 가능)<br>
  5. text()   해당 선택자 안에 text 삽입
  6. val('변형될 value') ; value값 변형★
  7. css('속성', '속성값') 
ex) $('#abc').css('color','red'); id가 abc인 엘리먼트의 css color를 red로 바꿈<br>
  8. each ; 배열 처리함수 
<pre>
[each함수 설명](https://webclub.tistory.com/455)<br>
each엔 두가지 방법이 있다.
1. $.each(object, function(index,item){} );
var obj = { 이름 : 'aaa', 비번 : '111' };
이라면 index는 '이름','비번'이 들어가고 item은 'aaa','111'이 순서대로 들어간다
2. $('selector').each(function(index,item){} )
selector 이 여러개 일 때 함수로 처리하는것이다 item대신에
this로 하기도 한다.
</pre>
  9. addClass ; 클래스 추가
  10. removeClass ; 클래스 삭제
  11. append : 엘리먼트의 내용 뒤에 추가한다.
  12. prepend : 엘리먼트의 내용 앞에 추가한다.
  13. attr : 속성을 변경 하거나 가져올 수 있다.
ex) $( 'div' ).attr( 'class' ); :div의 class의 이름을 가져온다.<br>
ex) $( 'h1' ).attr( 'title', 'Hello' ); : 속성을 추가한다. <br>
혹시 속성 제거하고 싶으면 .removeAttr()사용 <br>
<pre>  
※ 이벤트 관련 함수들
     click(콜백함수), focus(콜백함수), etc...
     off(), trigger()..
  ※ aJax관련 함수들 : $.get(), $.post(), $.ajax() ★
</pre>