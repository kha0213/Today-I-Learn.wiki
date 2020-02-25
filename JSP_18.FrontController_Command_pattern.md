200222 JSP_18.FrontController_Command_pattern
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0. url-pattern
1. 디렉터리 패턴
파일 안의 디렉터리 형태로 서버의 해당 컴포넌트(servlet)를 찾아서 실행하는 구조

2. 확장자 패턴
확장자 형태로 서버의 해당 컴포넌트를 찾아서 실행하는 구조<br>
ex) xxx.do 라고 하면 .do로 끝나는 모든 서버가 mapping되어 있는 servlet으로 간다.
## 1. FrontController 패턴
[패턴 설명](https://oper6210.tistory.com/97)<br>
클라이언트의 다양한 요청을 url 패턴으로 .do처럼 모든 요청을 처리하는 servlet을 만든다.

## 2. Command 패턴
클라이언트로 받은 요청들에 대해서 servlet이 작업을 직접 처리하지 않고 각각의 요청 처리 클래스가<br>
요청을 처리하도록 나눈다. 그 servlet의 공통의 interface로 만들어 처리한다.
