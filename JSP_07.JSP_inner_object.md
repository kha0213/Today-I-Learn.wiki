200206 JSP_07
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.JSP 내장객체의 종류
<pre>
(1)config
(2)application
(3)out
(4)exception
</pre>

### 2.config
<pre>
.getInitParameter("name") : web.xml안에 parameter값을
가져올 수 있다.
</pre>
### 3.application
<pre>
context-param값을 가져올때는 application객체로부터
.getInitParameter()로 가져올 수 있다.
--application객체의 것은 웹 어플리케이션의 모든 파일에서
가져 올 수 있다.
.setAttribute("name","value") : 값 설정
.getAttribute("name") : 값 가져옴(가져올 때는 무조건 String으로 형변환)
ex) (String)application.getAttribute("name")
String appPath = application.getContextPath(); //contextPath와 같다
String absolutePath = application.getRealPath("."); //현 프로젝트의 절대경로
</pre>
### 4.out
<pre>
여러가지가 있지만 대부분 
out.println() 만 쓴다.
</pre>
### 5.exception
<pre>
지시어로 &lt;%@ page errorPage="er.jsp" %&gt;로 해줘야
혹시 모를 에러에 저 페이지로 넘어간다.
er.jsp에는 &lt;%@ page isErrorPage=true %&gt;가 있어야한다.
 &lt;% response.setStatus(200); %&gt; //크롬을 제외한 다른 브라우저는 이것도 있어야한다.
</pre>