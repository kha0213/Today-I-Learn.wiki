200214 JSP_14
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[opentutorials JDBC설명](https://opentutorials.org/module/3569/21222)
## 1. JDBC뜻
<pre>
1. JDBC란?
자바에서 데이터베이스를 사용하기 위한 절차에 대한 규약입니다.
DBMS에 따라 DB를 다루는 방식이 다르다면, 사용자는 알아야 할 것이 매우 많을 것입니다.
그래서 JDBC를 통해 추상화된 인터페이스를 제공하기만 하고, 각 벤더들( Oracle, Mysql 등.. )은 
각자의 DBMS에 맞게 구현을 해놓은 상태입니다.
사용자는 특정 DBMS를 사용하기 위해, 각 벤더에서 개발해놓은 드라이버를 설치하면 됩니다.
그리고 DB에 접근하기 위한 인터페이스는 JDBC에서 제공하는 API를 사용하면 됩니다.
</pre>
## 2. JDBC연결 방법
[JDBC연결방법](https://sas-study.tistory.com/116)
<pre>
(1) 오라클에서 제공하는 *.jar 파일 필요 (ex. ojdbc6.jar)
(2) jar 파일 lib폴더에 붙여넣고
(3) eclipse build path에서 Add jar하자
</pre>
## 3. JDBC 객체
<pre>
(1)Connection 객체 : 접속 & 해제 & 트랜잭션 담당
(2)Statement 객체 : java에서 oracle에 명령어를 전달하는 객체 (오라클 문법을 String 변수로 받는다)
*2-1 PrepareStatement 객체 : 2번과 같지만 ? 로 임의의 String변수를 미리 받은다음 set 할 수 있다.
(3)ResultSet 객체 : return이 select문에서 수행할 문장을 반환한다.
</pre>