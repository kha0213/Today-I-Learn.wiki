200205 JSP_06
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.servlet 초기화 파라미터 web.xml에 기술
<pre>
servlet가 실행될 때 초기화값으로 지정하고 싶은값이 있을 때
web.xml에 기술하여 실행할 수 있다.
&lt;servlet&gt;
   &lt;servlet-name&gt;임시이름&lt;/servlet-name&gt;
   &lt;servlet-class&gt;(servlet경로)&lt;/servlet-class&gt;
   &lt;jsp-file&gt;filename.jsp&lt;/jsp-file&gt; //이것도가능
   //여기에 넣고싶은 parameter넣는다.
   &lt;init-param&gt;
        &lt;param-name&gt;id&lt;/param-name&gt;
        &lt;param-value&gt;younglong&lt;/param-value&gt;
        &lt;param-name&gt;pw&lt;/param-name&gt;
        &lt;param-value&gt;long1234&lt;/param-value&gt;
   &lt;/init-param&gt;
&lt;/servlet&gt;

&lt;servlet-mapping&gt;
   &lt;servlet-name&gt;임시이름&lt;/servlet-name&gt; //위에 임시이름과 같아야함
   &lt;url-pattern&gt;url-mapping이름&lt;/url-pattern&gt;
&lt;/servlet-mapping&gt;
</pre>

## 2.servlet 초기화 파라미터 @(어노테이션)을 이용
<pre>
servlet클래스 위에 @WebServlet 어노테이션을 선언한다.
그 안에 urlPatterns={"URLmapping"},
initParam={name="id",value="longlong"}
</pre>

## 3.web.xml에 공유 데이터 
[web.xml 참조사이트](https://galid1.tistory.com/490?category=760535)
<pre>
프로젝트 전체에 있어서 공유하고 싶은 데이터가 있으면 web.xml에 입력한다.
(오라클 id,pw등 전체에 쓰일 일이 있을때)
(1)web.xml에 공유 데이터 기입
   &lt;context-param&gt;
      &lt;param-name&gt;id&lt;/param-name&gt;
      &lt;param-value&gt;longlong&lt;/param-value&gt;
   &lt;/context-param&gt;
(2)공유 데이터 사용
doGet메소드 안에
   String id = getServletContext().getInitParameter("id"); 로 가져와서 쓴다.
</pre>