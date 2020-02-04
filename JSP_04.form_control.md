200204 JSP_04
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.doGet_doPost 방식의 이해
<pre>
form태그에 사용자가 submit을 하게 되면 유효성 검증 후에
request객체에 사용자 정보가 넘어가는데 2가지 방식이 있다.
(1)doGet : 데이터가 웹 브라우저 URL에 노출되어 웹 서버로 전송
(2)doPost : 데이터가 HTTP Request에 포함되어 웹 서버로 전송
</pre>
## 2.doGet 과 doPost 이용방법
<pre>
form에서 method="get"과 method="post"로 원하는 방법으로 보낼 수 있다.
(default는 get방식이다.)
</pre>
## 3.doGet
<pre>
URL에 ?뒤에 name1=value1&name2&value2...방식으로 보낸다.
사용자 정보가 URL에 노출되어 보안에 위험하다.
URL에 전송하는 data가 한계가 있어 너무 많은 내용은 doPost로 보내야한다.
★★한글을 위해 response.setContentType("text/html;charset=utf-8")
을 입력한다.
</pre>
## 4.doPost
<pre>
mapping정보만 노출되기 때문에 보안에 강하다.
★★한글을 위해 request.setCharacterEncoding("utf-8")을 입력한다.
</pre>

## 5.form data receive
<pre>
★★★★ form태그에서 받는 값은 무조건 String이다!!
request.getParameter("name") : request객체에서 input의 name을 단 하나 return반환된다.(name이 하나이거나 최초의 name을 return할 때 사용)
request.getParameterValues("name") : 여러개의 데이터를 배열로 받는다.(하나도 배열로 받는다.)
Enumeration<String> names = request.getParameterNames();
parameter의 name을 알고 싶을 때 개발자 확인용으로 사용
</pre>