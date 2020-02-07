200207 JSP_08
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1.Cookie란?
<pre>
웹브라우저와 서버는 request와 response로 요청하고 응답한다. 하지만 이는 1회성 과정이다.
로그인과 같은 사용자의 정보가 서버에 저장이 되지 않아 cookie(요즘은 session이용)를 이용한다.
※쿠키는 서버에서 생성하지만 클라이언트측에 특정 정보를 저장(txt)로 하기 때문에 보안을 안좋다.
</pre>
## 2. cookie method
<pre>
쿠키 객체 생성후에 하나의 정보를 저장한다.
Cookie co1 = new Cookie(name,value);
.setMaxAge() : 쿠키 유효기간을 설정
.setValue() : 쿠키의 값을 설정
.setVersion() : 쿠키 버전을 설정
.getMaxAge() : 쿠키 유효기간 정보를 얻는다.
.getName() : 쿠키 이름을 얻는다.
.getValue() : 쿠키의 값을 얻는다.
.getVersion() : 쿠키 버전을 얻는다.
</pre>