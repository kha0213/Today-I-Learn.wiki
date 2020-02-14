200210 JSP_10
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[참조사이트](https://rongscodinghistory.tistory.com/70)
## 1.ErrorPage
<pre>
사용자에게 Errorpage를 보여주지 않기 위해 2가지 방법이 있다.
1. page 지시자를 이용한 방법(JSP에서 처리)
2. web.xml에 error-page를 등록(에러 유형에 따라 한번에 처리 가능)
</pre>

## 2.JSP page 지시자를 이용한 방법
<pre>
&lt;%@page errorPage="error.jsp" &gt; // 해당페이지에서 에러날 시 error.jsp로 이동

이제 error.jsp에서
&lt;%@page isErrorPage="true" &gt; //이렇게 입력해준다.
&lt;% response.setStatus(200); %&gt; //200은 정상페이지라는 의미이다. 익스플로어엔 
error페이지가 500코드가 되어 나타나지 않는 경우가 있긴 때문에 정상페이지로 바꿔줘야한다.
exception.getMessage() //에러 메세지
</pre>

## 3.web.xml에 등록하는 방식
<pre>

</pre>