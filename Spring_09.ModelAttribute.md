200402 Spring_09
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
## 1. Controller에 모든 메서드에 model.attribute 하고 싶다면?
Controller class 바로 아래 @ModelAttribute("")를 추가한다.
<pre>
ex)
@Controller
public class Mycontroller {
	@ModelAttribute("cnt")
	public int cnt() {
		return 5;
	}
	@ModelAttribute("list")
	public ArrayList<String> list() {
		ArrayList<String> list = new ArrayList<String>();
		list.add("test1");
		list.add("test2");
		list.add("test3");
		return list;
	}
}
이런 식으로 하면 Mycontroller에 모든 경로에 있는 메서드가 cnt와 list를 가지고 들어간다. 
</pre>