200401 Spring_08
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. form_data 받기 전 준비


## 2. 받는 방법 6가지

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
### (3). 2번에서 param 이름과 변수 이름이 같을 경우 바로 써도 된다.
<pre>
2번과 같은데 @RequestParam("") 생략 가능
ex)
public class MController{
@RequestMapping(value="join3")
public String join2(String name, String id, Model model) {
	model.addAttribute("name", name);
	model.addAttribute("id", id);
	return "member/result1";
	}
}
</pre>
### (4). ★ @ModelAttribute : 모든 요청경로에 공통으로 필요한 model attribute가 있을 경우 사용
@ModelAttribute로 한 번에 받을 수 있다.
<pre>
@RequestMapping("join4")
public String join4(@ModelAttribute("member") Member_dto member_dto) {
		return "member/result4";
	} 
</pre>
### (5). ★ dto의 변수이름과 input name이 같을 때
<pre>
@RequestMapping("join5")
	public String join5(Member_dto member_dto, Model model) {
		model.addAttribute("member", member_dto);
		return "member/result4";
	}
</pre>
### (6). ★★★★(최종) dto의 Class이름으로 자동 model.addAttribute
<pre>
@RequestMapping("join6")
public String join6(Member_dto member) {
	//model.addAttribute("member_dto", member); --이렇게 자동으로 들어감
	return "member/result6";
}
</pre>