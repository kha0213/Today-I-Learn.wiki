200326 Spring_03
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[스프링기초_컨테이너와 IoC](https://jjunii486.tistory.com/84)<br>
[스프링 프레임워크 컨테이너와 IoC](https://limmmee.tistory.com/13)<br>
[IoC제어권의 역전이란?](https://gangnam-americano.tistory.com/60)<br>
## 1.  컨테이너란?
컨테이너는 인스턴스의 생명주기를 관리하며, 생성된 인스턴스들에게 추가적인 기능을 제공하도록 하는 것<br>
컨테이너는 객체의 생성과 소멸을 알아서 컨트롤해준다

## 2. 스프링 컨테이너의 종류
1) BeanFactory 
Bean을 등록, 생성, 조회, 반환을 관리한다. getBean() 메서드로 불러온다.

2) ApplicationContext (**주로사용 한다**) <br>
BeanFactory기능에 추가적으로 국제화로 텍스트 메시지를 관리해준다.<br>
이미지 파일 자원을 로드할 수 있는 포괄적인 방법을 제공해준다.<br>
리스너로 등록된 빈에게 이벤트 발생을 알려준다.<br>


## 3. IoC의 개념
IoC는 (Inversion of Control, 제어권의 역전) 이라고 한다.<br>
인스턴스 생성부터 소멸까지 생명주기 관리를 컨테이너가 대신 해준다<br>