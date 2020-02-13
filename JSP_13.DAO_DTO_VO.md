200213 JSP_13
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[참조페이지](https://lemontia.tistory.com/591)
[connection pool 설명](https://www.holaxprogramming.com/2013/01/10/devops-how-to-manage-dbcp/)
## 1. DTO 뜻
<pre>
DTO(Data Transfer Object)는 VO(Value Object)로 바꿔 말할 수 있는데 
계층간 데이터 교환을 위한 자바빈즈를 말합니다.
여기서 말하는 계층간의 Controller, View, Business Layer, Persistent Layer를 말하며 
각 계층간 데이터 교환을 위한 객체를 DTO 또는 VO라고 부릅니다 
그런데 VO는 DTO와 동일한 개념이지만 read only 속성을 가집니다.
DTO는 get,set 메소드를 가져야하고 property이름과 변수이름이 같아야 하고 소문자로 시작해야합니다.
</pre>

## 2. DAO 뜻
<pre>
Data Access Object의 약자로 간단히 Database의 data에 접근을 위한 객체입니다. 
Database에 접근을 하기위한 로직과 비즈니스 로직을 분리하기 위해서 사용을 합니다
</pre>

## 3. VO 뜻
<pre>
VO(Value Object) 는 DTO와 혼용해서 쓰이긴 하지만 미묘한 차이가 있습니다.
VO는 값 오브젝트로써 값을 위해 쓰입니다. 자바는 값 타입을 표현하기 위해 불변 클래스를 
만들어서 사용하는데, 불변이라는 것은 readOnly 특징을 가집니다.
이러한 클래스는 중간에 값을 바꿀 수 없고 새로 만들어야 한다는 특징이 있습니다..
예를들어 Color클래스를 보면 Red를 표현하기 위해 Color.RED 등을 사용하며 getter기능만이 존재합니다.
</pre>

## 4. Connection Pool 뜻
<pre>
데이터베이스와 연결된 커넥션을 미리 만들어서 풀(pool) 속에 저장해 두고 있다가 필요할 때 
커넥션을 풀에서 쓰고 다시 풀에 반환하는 기법을 말한다.
웹 프로그램에서는 데이터베이스의 환경설정과 연결 관리 등을 따로 XML파일이나 속성 파일을 사용해서 관리하고,
이렇게 설정된 정보를 이름을 사용하여 획득하는 방법을 사용한다.
- 웹 컨테이너가 실행되면서 커넥션(connection) 객체를 미리 풀(pool)에 생성해 둡니다.
- DB와 연결된 커넥션(connection)을 미리 생성해서 풀(pool) 속에 저장해 두고 있다가 필요할 때에 가져다 쓰고 반환한다.
- 미리 생성해두기 때문에 데이터베이스에 부하를 줄이고 유동적으로 연결을 관리 할 수 있다.
</pre>

## 5. Connection Pool 속성
<pre>
maxActive : 커넥션 풀이 제공할 최대 커넥션 갯수 
whenExhaustedAction : 커넥션 풀에서 가져올 수 있는 커넥션이 없을 때 어떻게 동작할지를 지정.
0일 경우 에러 발생
1일 경우 maxWait 속성에서 지정한 시간만큼 커넥션을 구할때까지 기다림.
2일 경우 일시적으로 커넥션을 생성해서 사용
maxWait : whenExhaustedAction 속성의 값이 1일 때 사용되는 대기 시간.
단위는 1/1000초, 0보다 작을 경우 무한히 대기
maxIdle : 사용되지 않고 풀에 저장될 수 있는 최대 커넥션 갯수.
음수일 경우 제한이 없음
minIdle : 사용되지 않고 풀에 저장될 수 있는 최소 커넥션 갯수. 
testOnBorrow : true일 경우 커넥션 풀에서 커넥션을 가져올 때 커넥션이 유효한지의 여부를 검사 
testOnReturn : true일 경우 커넥션 풀에 커넥션을 반환할 때 커넥션이 유효한지의 여부를 검사 
timeBetweenEvctionRunsMillis : 사용되지 않는 커넥션을 추출하는 쓰레드의 실행 주기 지정.
양수가 아닐 경우 실행되지 않는다.
시간 단위는 1/1000초. 
numTestsPerEvictionRun : 사용되지 않는 커넥션을 몇 개 검사할 지 지정 
minEvictableIdleTimeMillis : 사용되지 않는 커넥션을 추출할 때 이 속성에서 지정한 시간 이상 
비활성화 상태인 커넥션만 추출. 양수가 아닌 경우 비활성화된 시간으로는 풀에서 제거되지 않음.
시간 단위는 1/1000초 
testWhileIdle : true일 경우 비활성화 커넥션을 추출할 때 커넥션이 유효한지의 여부를 검사해서 
유효하지 않은 커넥션은 풀에서 제거.
</pre>