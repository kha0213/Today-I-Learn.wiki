200202 JSP_02
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.request response 뜻
<pre>
request란? 웹브라우저를 통해 서버에 어떤 정보를 요청하는것
사용자가 서버에 요청하는것이라 이해하면 된다.
response란? 웹브라우저의 요청에 응답하는것을 말함
서버가 사용자에게 답을 하는거라 이해하면 된다.
</pre>
## 2.request method
<pre>
.getRemoteAddr(); 웹서버에 연결한 클라이언트의 IP주소
.getRequestURI() : contextPath/classname 이 리턴된다.
.getContextPath() : contextPath를 리턴
(★한글처리★).setCharacterEncoding("utf-8") : 인코딩을 바꾼다.(한글이 깨질때 utf-8로 바꿔주면 된다.)
.getParameter(String) : name에 해당하는 파라미터 값을 리턴.
.getParameterNames() : 모든 파라미터 이름을 구함.
.getParameterValues(String[]) : html의 submit에서 select나 checkbox처럼
여러개인 경우 배열로 받아준다.
.getServerPort(): 포트번호를 얻습니다.
</pre>
## 3.response method
<pre>
(★한글처리★).setContentType("text/html;charset=utf-8") : 내용타입을 정해준다.
PrintWriter out = response.getWriter(); : servlet에서 html을 쓰려면 불러와야한다.
.sendRediect("ex.jsp") : 해당내용을 ex.jsp페이지로 응답한다.
.getCharacterEncoding() : 응답할때 문자의 인코딩
.addCookie(Cookie) : 쿠키를 지정
.sendRedirect(URL) : 지정한 URL로 이동
</pre>


