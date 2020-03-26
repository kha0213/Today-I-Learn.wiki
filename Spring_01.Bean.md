200325 Spring_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[Spring bean설명](https://gmlwjd9405.github.io/2018/11/10/spring-beans.html)<br>
## 1. Bean 객체란?

Spring Bean은 애플리케이션의 객체이며 Spring IoC(Inversion of Control) 컨테이너에 의해 인스턴스화, 관리, 생성된다.<br>
Bean은 우리가 컨테이너에 공급하는 설정 메타 데이터(XML파일)에 의해 생성된다.<br>
 (*컨테이너는 이 메타 데이터를 통해 Bean의 생성, Bean Life Cycle, Bean Dependency(종속성) 등을 알 수 있다.)<br>
**!!! 해당 객체는 getBean()메서드를 통해 가져올 수 있다.**

## 2. Bean 주요 속성
* 주요 속성
* class(필수): 정규화된 자바 클래스 이름
* id: bean의 고유 식별자(name도 비슷 name은 여러개 생성 가능하나 둘다 유일해야함)
* scope: 객체의 범위 (sigleton, prototype)
* constructor-arg: 생성 시 생성자에 전달할 인수
* property: 생성 시 bean setter에 전달할 인수
* init method와 destroy method
## 2. XML based configuration file
<pre>
(1) 기본 bean 정의
&lt;bean id="..." class="..." &gt;&lt;/bean&gt;  -- bean 객체 생성
scope : 기본적으로 singleton객체이고, scope로 변경할 수 있다.
name, value, ref 값 가능 c: p:
</pre>

## 3. bean 객체 생성 2가지 방법
<pre>
(1)java에서 매개변수 있는 생성자 함수를 만들지 않았을 경우
xml의 bean 태그 안에 &lt;property name="..." value="..."/&gt;를 써준다.
!!단 Value가 ArrayList라면
&lt;property name="..."&gt;    
    &lt;list&gt;
         &lt;value&gt;값1&lt;/value&gt;
         &lt;value&gt;값2&lt;/value&gt;
    &lt;/list&gt;
&lt;/property&gt;
</pre>

(2)java에서 매개변수 있는 생성자 함수를 만들었을 경우
bean 태그 생성시 에러가 보인다. bean 태그 안에 constructor-arg 태그를 만들어
name과 value를 설정한다. ref도 가능하다.

## 4. bean 생명주기
![생명주기 img](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile29.uf.tistory.com%2Fimage%2F22107F505693B43E29E7AD)
(1) java단에 인터페이스를 implements를 받아 작성한다.<br>
EnvironmentAware : 먼저 환경이 설정될 때(가장 먼저 실행)<br>
InitializingBean : 빈 객체(컨테이너)가 생성되기 직전 실행<br>
DisposableBean : 빈 객체(컨테이너)가 소멸된 후 실행<br>
<br>
(2) @어노테이션을 이용
자바 상단에 import javax.annotation.*;를 import하고<br>
@PostConstruct 하고 public void init()메소드안에 초기화작업한다.<br>
@PreDestroy 하고 public void destory()메소드 안에 마무리작업한다.<br>
** xml파일에 &lt;context:annotation-config/&gt; ** 해야한다<br>

