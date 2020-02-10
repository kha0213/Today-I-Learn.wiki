200211 JSP_11
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.JavaBean이란?
<pre>
</pre>
## 2. JavaBean 사용법
<pre>
1. class에 getter와 setter을 꼭 설정해야한다.
</pre>

### 2-1. jsp:useBean
<pre> 
&lt;jsp:useBean id="빈이름" class="자바빈 클래스 이름" scope="범위" /&gt;
scope의 종류
(1)page : 생성된 페이지 내에서만 사용 가능
(2)request : 요청된 페이지 내에서만 사용 가능
(3)session : 웹브라우저의 생명주기와 동일하게 사용 가능
(4)application : 웹 어플리케이션 생명주기와 동일하게 사용 가능
</pre>

### 2-2. jsp:setProperty
<pre>
&lt;jsp:setProperty name="자바빈" property="이름" value="값"/&gt;
name : 프로퍼티 값을 변경할 자바빈 객체의 이름. <jsp:useBean> 액션 태그의 id 속성에서 지정한 값을 사용
property : 값을 지정할 프로퍼티의 이름
value : 프로퍼티 값. 표현식 사용가능
</pre>
### 2-3. jsp:getProperty
<pre>
&lt;jsp:getProperty name="자바빈" property="이름" /&gt;
name : <jsp:useBean> 액션 태그의 id 속성에서 지정한 값을 사용
property : 값을 가져올 프로퍼티의 이름
</pre>
