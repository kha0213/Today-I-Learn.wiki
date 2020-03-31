200330 Spring_07
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0. mvc 패턴이란?
![mvc이미지](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile9.uf.tistory.com%2Fimage%2F2579684F565BF9D02A3942)
## 1. model_view_controller 
model(JavaBean): 데이터를 처리하는부분(데이터 받고 보내고)<br>
view(Jsp): 사용자에게 보여지는 화면 <br>
controller(Servlet) : Model과 View를 연결 <br>
## 2. controller에서 -> controller로 보내기
spring에서 controller에서 return값으로 view를 생성하면 자동으로 뒤에 .jsp가 붙어 view단으로 가게된다.<br>
controller에서 다시 controller로 보내고 싶으면 앞에 redirect:나 forward:를 붙이면 된다.<br>
<pre>
ex)return "redirect:view"; 이런식으로 보낼 수 있다.
</pre>
redirect: request객체 다시생성 <br>
forward: request객체 그래도 가지고 감 <br>

## 3. mvc 0330 Spring_07
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 0. mvc 패턴이란?
![mvc이미지](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile9.uf.tistory.com%2Fimage%2F2579684F565BF9D02A3942)
## 1. model_view_controller 
model(JavaBean): 데이터를 처리하는부분(데이터 받고 보내고)<br>
view(Jsp): 사용자에게 보여지는 화면 <br>
controller(Servlet) : Model과 View를 연결 <br>
## 2. controller에서 -> controller로 보내기
spring에서 controller에서 return값으로 view를 생성하면 자동으로 뒤에 .jsp가 붙어 view단으로 가게된다.<br>
controller에서 다시 controller로 보내고 싶으면 앞에 redirect:나 forward:를 붙이면 된다.<br>
<pre>
ex)return "redirect:view"; 이런식으로 보낼 수 있다.
</pre>
redirect: request객체 다시생성 <br>
forward: request객체 그래도 가지고 감 <br>

## 3. RequestMethod.POST & GET 둘다
<pre>
@RequestMapping(value="list",method = {RequestMethod.POST,RequestMethod.GET})
POST나 GET 둘 다 처리 할 수 있다.
</pre>

## 4. 새로고침(F5)시 반복작업 금지
class에 변수 하나를 줘서 원하는 경로에 변수 지정과 if문을 써준다.
<pre>
ex)
private int writable = 0;
@RequestMapping(value="write_view",method = RequestMethod.GET)
public String write_view() {
	writable = 1;
	return "mvcboard/write_view";
}
@RequestMapping(value="write", method = RequestMethod.POST)
public String write(BoardDto boardDto, Model model,HttpServletRequest request) {
	if(writable == 1) {
		service = new BWriteService();
		model.addAttribute("request", request);
		service.execute(model);
	}
	writable = 0;  // 이런식으로 변수 if지정을 하면 된다.
	return "forward:list.do";
}
</pre>