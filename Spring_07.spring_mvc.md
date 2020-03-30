200330 Spring_07
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. model_view_controller 
model(JavaBean):
view(Jsp):
controller(Servlet)
## 2. controller -> controller
spring에서 controller에서 return값으로 view를 생성하면 자동으로 뒤에 .jsp가 붙어 view단으로 가게된다.<br>
controller에서 다시 controller로 보내고 싶으면 앞에 redirect:나 forward:를 붙이면 된다.<br>
<pre>
ex)return "redirect:view"; 이런식으로 보낼 수 있다.
</pre>
redirect: request객체 다시생성 <br>
forward: request객체 그래도 가지고 감 <br>