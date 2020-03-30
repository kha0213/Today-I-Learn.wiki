200401 Spring_08
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. form_data 받기 전 준비


## 2. 받는 방법 4가지

### (1). HttpServletRequest 클래스를 이용해서 form 데이터를 전송받는다
Controller를 만들고 받는 변수 안에 HttpServletRequest 객체를 넣어 JSP와 동일하게 받는다
<pre>
ex)
@Controller
public class MController {
	@RequestMapping(value="member/join1")
	public String member(HttpServletRequest request,Model model) {
		String name = request.getParameter("name");
		String id = request.getParameter("id");
		model.addAttribute("name", name);
		model.addAttribute("id", id);
		return "member/result1";
	}
}
</pre>
### (2). @RequesParam 어노테이션을 이용해서 데이터를 전송받는다
<pre>
받는 메소드 안에 @RequestParam("name") String name 이런식으로 받는다
ex)
public class MController{
@RequestMapping(value="join2")
public String join2(@RequestParam("name") String name,
		@RequestParam("id") String id,
		@RequestParam("pw") String pw,	Model model) {
	model.addAttribute("name", name);
	model.addAttribute("id", id);
	return "member/result1";
	}
}
</pre>
### (3). 데이터(커맨드) 객체를 이용하여 데이터가 많을 경우 간단하게 사용할 수 있다
### (4). @ModelAttribute : 모든 요청경로에 공통으로 필요한 model attribute가 있을 경우 사용