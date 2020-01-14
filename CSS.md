200115 CSS
==========
## 0.HTML과 CSS를 연결해주는 방법
<pre>
&lt;head&gt;
    &lt;meta charset="utf-8" /&gt;
    &lt;title&gt;&lt;/title&gt;
    &lt;style>

        [이 부분이 CSS들어간다]

    &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;

    [이부분에 HTML내용이 들어간다]

&lt;/body&gt;
</pre>
## 1.Selector_Declaration
<pre>
EX) li{ color : red ; text-decoration:underline; }
1. color,text-decoration : 속성
2. : 속성과 값의 연결연산자
3. red,underline : 속성의 value
4. ; 메소드 끝
</pre>
## 2.ID 선택자
<pre>
body에 여러개의 li가 있을 때 특정한 하나에 디자인 하고 싶을 때 id선언을 하자
구현이란 li를 속성변환하고싶으면
&lt;li id="dodo"&gt;구현&lt;/li&gt; body에 이렇게 하고
style(CSS) 부분에 #dodo{color:red;} 하면 된다.
</pre>
## 3.parent_child 선택자
<pre>
ul li{border:1px solid red;} 이러면 ul 밑의 ol만 적용되고
ul>li{} 하면 ul바로 밑에있는 ol만 적용된다.
ul,ol{}이러면 둘 다 적용
</pre>
## 4.pseudo class selector(가상 클래스 선택자)
<pre>
link : 방문한 적이 없는 링크
visited : 방문한 적이 있는 링크
hover : 마우스를 롤오버 했을 때
active : 마우스를 클릭했을 때
focus : 탭 키를 눌러보면 focusing 된 상태 focus는 스타일 끝에 쓰자
</pre>
## 5. inheritance
[상속 유무 정리](https://www.w3.org/TR/CSS21/propidx.html)