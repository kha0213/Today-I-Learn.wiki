200225 JSP_19.Forwarding
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. RequestDispatcher 클래스
servlet 또는 JSP에서 요청을 받은 후 다른 콤포넌트로 요청을 위임 할수 있다.<br>
이러한 방법은 2가지가 있는데 하나는 RequestDispatcher 클래스이고 또하나는 HttpServletResponse 클래스이다.<br>
<br>
**RequestDispatcher클래스의 경우 요청 받은 요청객체(request)를 위임하는 컴포넌트에 동일하게 전달 할 수 있다**<br>
쉽게 말하면 페이지 이동마다 request객체가 새로 생성되는데 생성하지 않고 이전 request객체를 넘기는 것이다.


**중요!! RequestDispatcher 로 forward는 request객체가 그대로 넘기고 response.sendRedirect는 새로운 request객체 생성 **