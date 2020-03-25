200325 Spring_01
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[Spring bean설명](https://gmlwjd9405.github.io/2018/11/10/spring-beans.html)<br>
## 1. Bean 객체란?
Spring Bean은 애플리케이션의 객체이며 Spring IoC(Inversion of Control) 컨테이너에 의해 인스턴스화, 관리, 생성된다.<br>
Bean은 우리가 컨테이너에 공급하는 설정 메타 데이터(XML파일)에 의해 생성된다.<br>
 (*컨테이너는 이 메타 데이터를 통해 Bean의 생성, Bean Life Cycle, Bean Dependency(종속성) 등을 알 수 있다.)<br>
**!!! 해당 객체는 getBean()메서드를 통해 가져올 수 있다.**

## 2. XML based configuration file

