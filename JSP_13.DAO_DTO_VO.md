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
</pre>