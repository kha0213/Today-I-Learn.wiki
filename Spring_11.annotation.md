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

*****************************************************************
@Component, @Service, @Controller, @Repository는 해당 클래스를 스프링컨테이너에
bean으로 자동생성해주는 클래스로 기능은 비슷하나. 가독성면에서 따로 써준다.
*****************************************************************
@Component : 나머지 3개가 Component를 상속받았다고 생각하면 비슷하다.
(Spring에서 관리되는 객체임을 표시하기 위해 사용하는 가장 기본적인 annotation이다. )
(scan-auto-detection과 dependency injection을 사용하기 위해서 사용되는 가장 기본 어노테이션이다.)

@Service : 해당 클래스가 서비스임을 명시. 기능은 Component와 같다

@Controller : 해당 클래스가 컨트롤러임을 명시 
(@RequestMapping 사용가능)

@Repository : 해당 클래스가 데이터 저장하는 클래스 (보통 DAO에 쓴다.)
(@Repository는 플랫폼 특정 exception을 잡아 Spring의 unchecked exception으로 뱉어내준다. )

@RequestMapping -클래스, 메소드
-특정 URL에 매칭되는 클래스나 메소드임을 명시(@Controller 밑에 사용)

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
(alias와 비슷) 파라미터로 객체를 받을 때 이름이 Class이름으로 들어가는데 이 이름을 변경해준다

@SessionAttribute -클래스
-세션상에서 모델의 정보를 유지하고 싶은 경우

@InitBinder -메소드
-파라미터를 수집해서 객체로 만들 경우 커스터마이징

@ResponseBody -메소드,리턴타입
-리턴 타입이 HTTP의 응답 메시지로 전송

@RequsetBody -파라미터
-요청 문자열이 그대로 파라미터로 전달



</pre>