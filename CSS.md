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
body에 두개의 li가 있을때 
 &lt;li&gt;개발&lt;/li&gt;
 &lt;li&gt;구현&lt;/li&gt;
'구현'에만 Design 하고 싶을 때 id선언을 하자
&lt;li id="dodo"&gt;구현&lt;/li&gt; body에 이렇게 하고
style(CSS) 부분에 #dodo{color:red;} 하면 된다.

</pre>