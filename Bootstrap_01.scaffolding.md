200223 Bootstrap_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[참조사이트](https://unikys.tistory.com/371)<br>
[getbootstrap_gridSystem설명](https://getbootstrap.com/2.3.2/scaffolding.html#gridSystem)<br>
## 0. 설치방법
<pre>
https://getbootstrap.com/ 가서 다운로드 후 압축풀면
css, js, img가 있다 그걸 프로젝트내에 복사해주면 끝
</pre>
## 1.grid system
<pre>
grid system(화면 분할방식이다)
Bootstrap에서는 화면을 총 12등분을 해놓아서
div class="row"로 화변 분할을 한다. 그 아래 span의 합을 12가 되게 만들면 된다.
ex)
&lt;div class="row"&gt;
  &lt;div class="span4"&gt;...&lt;/div&gt;
  &lt;div class="span8"&gt;...&lt;/div&gt;
&lt;/div&gt;   // 4 : 8 로 등분하였다.
</pre>
## 2.fluid grid system
<pre>
grid system 처럼 12등분 방식이지만 화면을 100%로 사용한다.(여백없이 시작한다.)
</pre>