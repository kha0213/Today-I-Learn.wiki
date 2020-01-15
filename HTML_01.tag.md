200114 HTML_01
======
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
### 0.HTML cheat sheet
![html_cheat_sheet](https://user-images.githubusercontent.com/56239469/72397100-212b8d80-3782-11ea-9cb2-c45ea14091ee.jpg)
### 1.HTML 구조
<pre>
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt; (탭 위의 제목)
  &lt;/title&gt;
  &lt;style&gt;
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  본문
&lt;/body&gt;
&lt;/html&gt;
</pre>
### 2.글자 관련 태그
<pre>
&lt;h1&gt; ~ &lt;h6&gt; 제목 관련 태그(자동개행)
&lt;p&gt; 본문(자동개행)
&lt;br&gt; 개행
&lt;a href="http://www.google.com"&gt; 구글 &lt;/a&gt; (구글 클릭하면 사이트 연동)+target,title(마우스)
&lt;b&gt;, &lt;String&gt; 글씨 굵게
&lt;i&gt; 이텔릭체
&lt;ins&gt; 언더라인
&lt;del&gt; 삭제라인
&lt;sub&gt; &lt;sup&gt; 위, 아래 첨자
</pre>
### 3.목록 태그
<pre>
&lt;ol&gt; 1,2,3등 순서가 있는 목록태그
&lt;ul&gt; ■ 처럼 순서가 없는 목록태그
     &lt;li&gt; 목록 안에 들어가는 요소
&lt;dl&gt; 정의목록태그
    &lt;dt&gt; dl안의 정의 용어 태그
    &lt;dd&gt; dt의 정의 설명 태그
</pre>
### 4.표 태그
<pre>
&lt;table&gt; 표 시작
    &lt;caption&gt; 제목 &lt;/caption&gt;
    &lt;tr&gt; tr로 행을 나타냄
        &lt;td&gt; tr안에 열을 나타냄 rowspan으로 행합침 colspan으로 열합침
        &lt;/td&gt; 
    &lt;/tr&gt;
&lt;/table&gt;
</pre>