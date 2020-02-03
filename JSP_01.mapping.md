200202 JSP_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.Servlet mapping 이유
<pre>
URL을 그대로 하면 호스트 밑의 경로가 다 나오게 된다.(패키지와 그 java파일 이름까지)
보안에도 취약하고 URL주소도 복잡하기 때문에 간결한 URL을 위해 mapping을 한다.
</pre>
## 2.web.xml파일을 이용한 맵핑
<pre>
wep-app 사이에 있어야한다.
web.xml파일에 다음과 같이 입력한다. 
&lt;servlet&gt;
    &lt;servlet-name&gt;ex&lt;/servlet-name&gt; //가운데ex는 임시이름
    &lt;servlet-class&gt;com.yl.ex1&lt;/servlet-class&gt; //com...은 실제 입력할URL
&lt;/servlet&gt;
&lt;servlet-mapping&gt;
    &lt;servlet-name&gt;ex&lt;/servlet-name&gt; //위에 임시이름과 같아야 한다.
    &lt;url-pattern&gt;/SE&lt;/url-pattern&gt; //SE가 뒤에 입력된다.
&lt;/servlet-mapping&gt;
</pre>
## 3.Java-파일을 이용한 맵핑
<pre>
해당 java파일에
@WebServlet("/SE1") 이라고 하면 SE1로 자동 mapping이 된다.
@WebServlet(name = "HelloWorld", urlPatterns = { "/SE1" }) 이렇게 해도 된다.
</pre>