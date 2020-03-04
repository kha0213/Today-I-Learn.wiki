200305 JQuery_02
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. chain이란?
<b>jQuery</b>의 모든 메소드는 리턴값으로 자신의 context를 포함한 wrapper object를 리턴하여<br>
연속적으로 명령을 내릴 수 있다.<br>
<pre>
ex)jQuery('#tuto').attr('href','http://google.com').attr('target','_blank').css('color','red')
</pre>
이런식으로 메소드를 연속적으로 사용할 수 있다.<br>

## 2. 탐색(traversing)
[https://api.jquery.com/category/traversing/](https://api.jquery.com/category/traversing/)<br>
[도움되는 사이트](http://www.g9com.com/go-mh1004.html)<br>
chain의 대상을 바꿔서 chain을 계속 연결할 수 있다.<br>
대표적으로 <b>find()</b>와 <b>end()</b>가 있다.<br>
ex)
<pre>$('ul').find('.foo').css('color','blue').end().css('color','white');</pre>
처음 ul을 선택하고 class가 foo를 선택해 css를 바꾸고 end면 find한게 끝나서 다시 ul이 된다.<br>
ul의 css를 바꿔주었다.<br>