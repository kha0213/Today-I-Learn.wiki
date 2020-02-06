200205 JSP_05
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.Servlet과 JSP와의 차이
<pre>
Servlet : 주로 JAVA코드로 이용한다. 파일은 xxx.java이고 컴파일은 xxx.class이다.
JSP : HTML과 JAVA코드를 합하여 만든다. 파일은 xxx.jsp이고 컨테이너에 의해
xxx_jsp.java로 변경되고 xxx_jsp.class로 컴파일된다.
</pre>
## JSP 주요 스크립트
<pre>
JSP파일안의 주요 스크립트를 넣어서 실행 후
HTML의 소스보기를 해보면
태그 안의 Java코드는 아예 사라지고 HTML코드만 남는다.
(컨테이너가 자동적으로 HTML문법으로 바꾼다.)
HTML주석은 남고 JSP주석은 사라진다.
</pre>
### 1.선언 태그
<pre>
&lt;%! %&gt;

주로 이용은 Java의 멤버변수 또는 method를 선언할 때 이용한다.
(1)변수 선언 및 초기화
(2)객체 생성 및 인스턴스 초기화
(3)method 선언 및 정의
할 때 이용한다.
</pre>
### 2.스크립트릿 태그
<pre>
&lt;% %&gt;

JSP페이지에서 Java코드를 넣기 위한 태그
Java와 HTML을 혼합하여 쓸 수 있다. (HTML이 많이 쓰일 때
Servlet보다 편하다.)
주로 사용자에서 View를 보여주기 위해 쓰인다.
</pre>
### 3.표현식 태그
<pre>
&lt;%= %&gt;

Java의 변수 및 method의 반환값을 출력하는 태그
</pre>
### 4.지시어
<pre>
&lt;%@ %&gt;

서버에서 JSP페이지를 처리하는 방법에 대한 정의
1)page : 페이지 기본 설정
&lt;%@ page language="java" contentTpe"text/html;
charset=utf-8" pageEncoding="utf-8" %&gt;
2)include : include file 설정(외부파일 가져올 때 [ex]공통의header,footer)
&lt;%@ include file="header.jsp" %&gt;
3)taglib: 외부 라이브러리 태그 설정
&lt;%@ taglib url="http://..." prefix="c" %&gt;
</pre>
### 5.액션태그
<pre>
&lt;jsp:action&gt; &lt;/jsp:action&gt; : 표준 액션태그
&lt;c:set&gt; &lt;/c:set&gt; :커스텀 액션태그 (별도의 라이브러리 설치필요)
</pre>