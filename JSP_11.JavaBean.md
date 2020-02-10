200211 JSP_11
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0. JavaBean이란?
<pre>
자바빈은 JSP페이지의 디자인 부분과 로직부분을 나눔으로써 복잡한 자바코드를 줄이고 
프로그램의 재사용성을 증가시킨다.
</pre>
## 1. JavaBean 설계 규약
<pre>
1. 멤버변수마다 별도의 get/set 메소드는 존재해야 한다.
2. get 메소드는 매개변수가 존재하지 않아야한다.
3. set 메소드는 반드시 하나 이상의 매개변수가 존재해야 한다.
4. 생성자는 매개변수가 존재하지 않아야 한다.
5. 멤버변수의 접근제어자는 private이고 각 set/get메소드의 접근제어자는 public, 
클래스의 접근제어자는 public으로 정의한다.
</pre>
## 2. JavaBean 사용법
<pre>
** 접근성을 위해 property와 param과 class의 변수이름을 모두 동일하게 작성하자.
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
