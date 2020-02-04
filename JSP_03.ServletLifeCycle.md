200204 JSP_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0.servlet 생성 시 기본 method
<pre>
servelt 생성할 때
init, doGet, doPost, doGet, doPost 등등 메소드를 기본생성 할 수 있다.
(override해도 됨)
</pre>
## 1.Servlet 생명주기
<pre>
총 5단계로 나눈다. 원하는 메소드를 override를 한다.
@PostConstruct
init() 생성시
service : 잘 이용을 안하고 실제로는 doGet, doPost에 기술
destroy() 종료시
@PreDestroy
</pre>

### (1)service
<pre>
client의 요청이 들어올 때 실행 (service메소드 없으면 doGet or doPost 실행됨)
보통 사용을 잘 안한다.
</pre>
### (2)init
<pre>
객체가 만들어질 때 최초에 한 번 실행
주로 데이터 서버에 로그인 아이디와 패스워드를 변수에 담을 때 등
시작 시 필요할 때 이용
비슷한 내용으로 
@PostConstruct
private void postConstruct() {} //postConstruct 메소드 이름은 아무거나 지정
init 직전에 실행된다.
</pre>
### (3)doGet
<pre>
client의 요청이 get방식으로 들어올 때
</pre>
### (4)doPost
<pre>
client의 요청이 post방식으로 들어올 때
</pre>
### (5)destroy
<pre>
객체가 메모리에서 해제(끝낼 때)
주로 자원해제를 한다던가 메소드가 끝나고 반납해야할 때 사용
비슷한 내용으로
@PreDestroy
private void preDestroy() {} //preDestroy메소드 이름은 아무거나 지정
destroy 후에 실행된다.
</pre>
