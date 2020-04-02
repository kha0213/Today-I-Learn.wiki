200403 Spring_11
=============
#### [Today_I_Learn으로 가기](https://github.com/kha0213/Today-I-Learn)
[annotation 종류](https://gmlwjd9405.github.io/2018/12/02/spring-annotation-types.html)<br>
## 1. annotation이란?

## 2. annotation 종류
<pre>
@Autowired - 생성자, 메소드, 변수
- 객체 자동 주입 (단 같은 클래스 객체가 2개 이상이면 exception발생)

@Qualifier("name") - Autowired 바로 밑에 생성
- Autowired에 객체가 2개 이상일 때 id또는 bean객체에 &lt;qualifier&gt;를 입력하여 대상을 명확하게 해준다.

@Inject 
- Autowired와 같은 객체 자동 주입 기능 (@Named(Value="")로 객체 판별 가능)

@Controller - 클래스
-컨트롤러 객체임을 명시

@RequestMapping -클래스, 메소드
-특정 URL에 매칭되는 클래스나 메소드임을 명시

@RequestParam -파라미터
-요청에서 특정한 파라미터 값을 찾아낼 때 사용

@RequestHeader -파라미터
-요청에서 특정 HTTP 헤더 정보를 추출할 때 사용

@PathVariable -파라미터
-현재 URL에서원하는 정보를 추출할 때 사용

@CookieValue -파라미터
-현재 사용자의쿠키가 존재하는 경우 쿠키의 이름을 이용해서 쿠키값 추출

@ModelAttribute -메소드, 파라미터
-자동으로 해당 객체를 뷰까지 전달하도록 만든 것

@SessionAttribute -클래스
-세션상에서 모델의 정보를 유지하고 싶은 경우

@InitBinder -메소드
-파라미터를 수집해서 객체로 만들 경우 커스터마이징

@ResponseBody -메소드,리턴타입
-리턴 타입이 HTTP의 응답 메시지로 전송

@RequsetBody -파라미터
-요청 문자열이 그대로 파라미터로 전달

@Repository -클래스
-DAO 객체

@Service - 클래스
-서비스 객체

</pre>